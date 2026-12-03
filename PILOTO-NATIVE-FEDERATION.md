# Piloto Native Federation do perfil — não publicar

Branch experimental baseada em `f9d0aa21ffa9090d8a8e711b87e557f395ce07e7`. O build nativo expõe `./App` e `./Routes`; o target `webpack` preserva o formato anterior para comparação. Nenhum artefato desta branch foi implantado.

Com Node 24, `npm ci --legacy-peer-deps` e acesso ao pacote privado do Design System, execute `ng build --configuration development`, `ng build --configuration dev`, `hml` e `production`; execute o build legado com `ng run vyracare-app-profile-mfe:webpack:development --output-path=dist/profile-webpack` e os testes com `npm test -- --runInBand`. Não salve token de registry no repositório.

As URLs nativas dos ambientes no shell permanecem desativadas. Antes de publicação faltam entrega dual e versionada, autenticação e permissões reais, validação de ambiente e ausência de URLs cruzadas, CSP/CORS, cache, rollback, revisão de compartilhamento e testes no aplicativo. Os builds otimizados emitiram aviso de orçamento no CSS da listagem (4,77 kB vs 4 kB); o builder Webpack segue descontinuado. A compilação não comprova funcionamento integrado.
