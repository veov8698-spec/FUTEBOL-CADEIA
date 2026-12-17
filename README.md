# FUTEBOL CADEIA

Pacote organizado de animações de futebol (`.fbx`) e combate (`.uasset` UE 4.27).

## Estrutura

- `futebol_fbx/` — Personagem e animações de futebol em formato `.fbx`:
  - `personagem/` — Modelo do personagem (`personagem_mixamo_obj.fbx`)
  - `animacoes/goleiro/` — Defesas, quedas, reposição e posicionamento de goleiro
  - `animacoes/chutes_e_passes/` — Chutes, pênalti, voleio/bicicleta, cabeceio, joelhada e lateral
  - `animacoes/controle_de_bola/` — Recepção e domínio de bola
  - `animacoes/movimentacao/` — Corridas direcionais, idle ofensivo e transição
  - `animacoes/faltas_e_quedas/` — Carrinhos/tackles, tropeço, queda e levantamento
- `combate_ue4/` — Pacotes de animação de Kickboxing & Muay Thai (estrutura UE 4.27 preservada):
  - `Kickboxing_MuayThai_V1_4.27/` — 19 animações, mesh e textura
  - `Kickboxing_MuayThai_V2_4.27/` — 21 animações, manequim demo, materiais e mapa showcase
