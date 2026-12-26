# 33Doctor Downloads — contexto

Repositório **público** só de distribuição. Os instaladores ficam nas Releases do GitHub; não há código aqui.

## Releases
- Versão publicada: consultar `gh release list -R tiagomarcal55/33doctor-downloads` (não copiar números aqui).
- Linhas ativas e antigas: tabela do `README.md`.
- Quem aponta para cá: `33doctor-plataforma`, em `plataforma/servidor/app/aparelho/versoes.py` (Desktop e Android) e
  `conector_release.json` (Conector). Publicar a Release e atualizar esses arquivos fazem parte da mesma entrega.

## Regras
- Público: nunca publicar segredos, `.env`, chaves de assinatura nem dados de pacientes, nem em notas de release.
- O código e o build ficam em `tiagomarcal55/33doctor-plataforma` (`clientes/`); aqui só entram os binários finais.
- Versão nova: tag `<linha>-v<versão>`, notas curtas em pt-BR e o `sha256` exigido pelo guia do app
  (`docs/operacao/crm-desktop.md`, `crm-android.md` e `docs/guia/conector-onboarding.md` na plataforma).

## Pendências
- Nenhuma registrada.
