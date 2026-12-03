# Aniversário do Arthur — Telão Interativo (versão Firebase)

Reescrita do `index.html` do repositório `thewl91/niver_arthur_fla` para
trocar o PeerJS pelo Firebase Realtime Database (projeto `golagolwl`,
o mesmo banco do Gol a Gol).

## O que mudou

- **Fim do PeerJS.** Não há mais conexão P2P direta entre telão e
  celular, nem ID de sala aleatório. O transporte agora é o Firebase
  Realtime Database, que funciona entre redes diferentes (Wi-Fi, 4G/5G).
- **QR Code FIXO.** O QR do telão codifica sempre a mesma URL:
  `https://thewl91.github.io/niver_arthur_fla/?enviar=1`
  Pode imprimir sem medo — ele nunca muda ao recarregar o telão.
- **Dois modos na mesma URL:**
  - sem parâmetro → modo **TELÃO** (slideshow + QR fixo + painel do admin);
  - com `?enviar=1` → modo **CONVIDADO** (escolhe moldura, escreve o
    nome, tira/escolhe a foto, ajusta e envia).
  - `?sala=...` ainda abre o modo convidado, só para não quebrar QRs
    antigos já impressos — o ID é ignorado.
- **Banco de dados.** Fotos em `/niver-arthur/fotos`, cada uma como
  `{ nome, moldura, imagem, criadoEm, status }`. A imagem é a foto já
  composta com a moldura, comprimida no navegador do convidado
  (máx. 1000 px no lado maior, JPEG 0.75) antes de enviar.
- **Tempo real de verdade.** O telão escuta o banco (`onValue` /
  `child_added`): a foto nova entra na fila do slideshow sozinha,
  sem recarregar. Se o Firebase não conectar, aparece um aviso
  vermelho na tela em vez de fingir que está online.
- **Fotos não ficam mais só no telão.** Antes elas iam para o
  IndexedDB do aparelho do telão. Agora vivem no Firebase — qualquer
  telão aberto na mesma URL vê as mesmas fotos.
- **Admin:** aprovar / ocultar / excluir fotos da fila, limpar todas,
  compartilhar no WhatsApp e gerar o vídeo do slideshow — tudo como
  antes. Tempo de slide, transição, ordem e senha continuam iguais
  (senha padrão `arthur2026`, guardada só neste aparelho, nunca no
  banco). Tempo/transição/ordem também são sincronizados via
  `/niver-arthur/config`, para valer em qualquer telão aberto.

## O que foi preservado

- Todo o visual (cores, fontes, telão, QR no canto, toast de foto nova).
- As molduras `moldura1.jpg` / `moldura2.jpg` e o recorte do branco
  (flood fill), com arrastar, pinça e botões de ajuste no celular.
- Painel do administrador (tempo 2–30 s, efeitos fade/slide/zoom,
  ordem mais recentes / chegada / aleatório, senha).
- Exportar vídeo (MP4/WebM) e compartilhar no WhatsApp.

## O que falta no Firebase (antes da festa)

No console do Firebase, projeto `golagolwl` > Build > Realtime
Database > Regras, deixe o banco em **modo de teste** para a festa
(leitura e escrita liberadas):

```json
{
  "rules": {
    "niver-arthur": { ".read": true, ".write": true }
  }
}
```

Depois da festa, troque por regras restritas. O modo de teste expira
em 30 dias. Não é preciso criar outro projeto nem outro banco: o
caminho `/niver-arthur/...` é separado do `/golagol/...` do Gol a Gol
dentro do mesmo projeto.

## Como testar

1. Suba este `index.html` para o repositório `thewl91/niver_arthur_fla`
   (substituindo o atual) e aguarde o GitHub Pages atualizar
   (1 a 2 min).
2. Abra `https://thewl91.github.io/niver_arthur_fla/` num aparelho
   (o telão) e deixe aberto. O QR Code tem que ser sempre o mesmo,
   mesmo recarregando a página.
3. Com outro celular, **em outra rede** (ex.: 4G, com o telão no
   Wi-Fi), escaneie o QR impresso ou abra
   `https://thewl91.github.io/niver_arthur_fla/?enviar=1`.
4. Escolha a moldura, escreva o nome, tire a foto e envie.
5. A foto tem que aparecer no telão em poucos segundos, sem recarregar.
6. No telão, abra o Admin (senha `arthur2026`), oculte e aprove a
   foto de novo, e exclua uma foto de teste.

## Arquivos

- `index.html` — o site novo, completo, pronto para subir.
- `original-index.html` — cópia do `index.html` antigo (PeerJS),
  guardada só como referência.
- `README.md` — este arquivo.
