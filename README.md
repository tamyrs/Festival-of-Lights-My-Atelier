# Festival-of-Lights-My-Atelier

Um cozy game / simulação criativa 2D para estudantes e jogadores casuais que gostem de jogos relaxantes.

## Ideia inicial do jogo (GDD)
O jogador administra um pequeno ateliê de lanternas de papel. Ele recebe encomendas, escolhe o formato (redondo, cilíndrico ou quadrado), personaliza com cor (vermelho, amarelo, azul, verde ou rosa) e estampa (flores, estrelas ou lua), e entrega para ganhar moedas. Meta final: concluir 10 pedidos e acumular 200 moedas para que o Festival das Luzes aconteça.


## 🛠️ Estrutura do projeto

O projeto utiliza uma única cena principal, com diferentes painéis de interface que são ativados e desativados conforme a interação do jogador.

A interface é construída utilizando Canvas e elementos de UI da Unity.

Principais painéis:

- `Painel_MenuInicial`

- `Painel_Instrucoes`

- `Painel_HUD_Superior`

- `Painel_Atelie`

- `Painel_Bancada`

- `Painel_Festival`

## ✅ O que já foi desenvolvido

### Interface e navegação

- [x] Estrutura inicial do Canvas.

- [x] Configuração do Canvas Scaler para diferentes resoluções.

- [x] Criação dos painéis principais.

- [x] Estrutura do menu inicial.

- [x] Estrutura do painel de instruções.

- [x] Estrutura do HUD.

- [x] Estrutura do painel do ateliê.

- [x] Estrutura do painel da bancada.

### Sistema de personalização das lanternas

A bancada possui três categorias de personalização:

**Formatos:**

- Redondo.

- Cilíndrico.

- Quadrado.

**Cores:**

- Vermelho.

- Amarelo.

- Azul.

- Verde.

- Rosa.

**Estampas:**

- Flores.

- Estrelas.

- Lua.

Também foram desenvolvidos:

- [x] Painéis de seleção com interação por mouse.

- [x] Efeito de destaque ao passar o mouse sobre as categorias.

- [x] Destaque visual dos botões selecionados.

- [x] Troca de formato da lanterna.

- [x] Troca de cor da lanterna.

- [x] Criação de máscaras individuais para cada formato.

- [x] Limitação visual das estampas pelas máscaras.

- [x] Repetição das estampas em blocos utilizando Image Type Tiled.

- [x] Preparação do sistema de troca dinâmica de estampas.

### Scripts principais

**PreviewLanterna.cs**

- Controla a visualização das lanternas.

- Atualiza o formato selecionado.

- Atualiza a cor.

- Atualiza as estampas nas três imagens de preview.

**SelecaoLanterna.cs**

- Controla a seleção entre os três formatos.

- Atualiza o destaque visual dos botões.

- Chama o método de atualização do preview.

**SelecaoTinta.cs**

- Controla a seleção das cores.

**SelecaoPadrao.cs**

- Controla a seleção das estampas.

- Atualiza o destaque visual dos botões.

- Envia a estampa escolhida para o PreviewLanterna.

**HoverLanternas.cs e HoverPainelLanternas.cs**

- Controlam a interação de mouse e a exibição dos painéis de seleção.

## ⚠️ Problema pendente

### Troca dinâmica de estampas e formatos

Durante a implementação da troca dinâmica de estampas, surgiu um problema no preview das lanternas.

Comportamento observado:

- As lanternas estavam aparecendo corretamente antes das alterações.

- As três máscaras foram configuradas e estavam funcionando individualmente.

- As estampas estavam repetindo corretamente dentro das máscaras.

- Após a implementação da troca dinâmica, as lanternas deixaram de aparecer normalmente no Play Mode.

- Ao ativar manualmente a lanterna redonda na Hierarchy, ela voltou a aparecer.

- Ao trocar o formato, a lanterna continuou aparecendo em alguns testes, mas a estampa desapareceu.

Não foram encontrados erros vermelhos no Console durante as últimas verificações.

**Atenção:** a troca dinâmica de estampas ainda precisa ser testada e corrigida. Não considerar esse sistema finalizado.

### Último ponto de desenvolvimento

A equipe deve verificar:

1. Se a Hierarchy está organizada corretamente, com cada estampa dentro da sua respectiva máscara e cada máscara dentro da imagem da lanterna.

2. Se as referências de Image no componente PreviewLanterna estão corretas.

3. Se o campo Preview Lanterna do componente SelecaoPadrao está conectado ao objeto Area_PreVisualizacao.

4. Se os objetos das lanternas estão sendo ativados e desativados corretamente.

5. Se a troca de formato está preservando a estampa selecionada.

É importante testar cada formato individualmente antes de continuar implementando novas funcionalidades.

## 📌 Próximas etapas do desenvolvimento

### 1. Finalizar a personalização das lanternas

- [ ] Corrigir o problema de desaparecimento das estampas.

- [ ] Garantir que a troca de formato funcione corretamente.

- [ ] Garantir que a estampa escolhida permaneça ao trocar o formato.

- [ ] Testar todas as combinações de formato, cor e estampa.

### 2. Sistema de pedidos

- [ ] Implementar os pedidos dos clientes.

- [ ] Exibir as características da lanterna solicitada.

- [ ] Comparar a lanterna produzida com o pedido.

- [ ] Implementar a confirmação da entrega.

### 3. Sistema de clientes

- [ ] Implementar a entrada e saída dos clientes.

- [ ] Configurar a apresentação dos pedidos.

- [ ] Implementar as expressões e reações dos NPCs.

### 4. Economia e progressão

- [ ] Implementar o sistema de moedas.

- [ ] Adicionar recompensa por pedidos corretos.

- [ ] Atualizar o contador de pedidos no HUD.

- [ ] Implementar o requisito de 10 pedidos e 200 moedas para liberar o Festival.

### 5. Festival das Luzes

- [ ] Implementar a condição de desbloqueio.

- [ ] Criar a transição para o painel do Festival.

- [ ] Desenvolver a apresentação final do jogo.

### 6. Testes e finalização

- [ ] Testar a navegação entre os painéis.

- [ ] Testar os sistemas de personalização e pedidos.

- [ ] Corrigir bugs encontrados.

- [ ] Revisar a interface e os elementos visuais.

- [ ] Realizar testes gerais do jogo


## Integrantes do grupo
- [Raquel Aires](https://github.com/RaquelAires)
- [Tamyres Matos](https://github.com/tamyrs)
- [Matheus Cirqueira](https://github.com/bandeirahx)