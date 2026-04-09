# Figuras-geom-tricas
link do clippy: [text](https://bennettfeely.com/clippy/)

1. A Tesoura: clip-path: polygon()
Esta é a propriedade mais poderosa para criar formas. O clip-path funciona literalmente como uma tesoura recortando a sua <div> original. Você passa para ele as coordenadas de onde quer que a tesoura passe.

Ele usa um sistema de coordenadas baseado em porcentagens (X, Y), onde:

*0% 0% é o canto superior esquerdo.

100% 0% é o canto superior direito.

0% 100% é o canto inferior esquerdo.

100% 100% é o canto inferior direito.*

Exemplo prático: O Triângulo
Para fazer um triângulo virado para cima, precisamos marcar 3 pontos na nossa div (que começa como um quadrado de 200x200 pixels):

Ponto 1 (Topo meio): Metade do caminho na horizontal, colado no teto vertical -> 50% 0%

Ponto 2 (Embaixo direita): Tudo para a direita, tudo para baixo -> 100% 100%

Ponto 3 (Embaixo esquerda): Tudo colado na esquerda, tudo para baixo -> 0% 100%

Quando juntamos isso no código, dizemos para o CSS ligar esses pontos:

```CSS
/*corta*/
/*usar o site pra facilitar a vida, é um calculo maneiro(odiaria fazer)*/
clip-path: polygon(50% 0%, 100% 100%, 0% 100%);
Tudo o que estiver fora desses pontos "desaparece", formando o triângulo! Formas como o pentágono, hexágono e estrela usam essa exata mesma lógica, apenas com mais pontos.https://bennettfeely.com/clippy/
```

**Para não precisar adivinhar de cabeça as porcentagens do clip-path (especialmente para formas complexas como estrelas), desenvolvedores usam ferramentas visuais. A mais famosa é um site gratuito chamado Clippy (CSS clip-path maker).**

**2. O Empurrão: transform: skew()**
O skew serve para "inclinar" ou "distorcer" o nosso retângulo original, como se você empurrasse a parte de cima dele para o lado enquanto a base fica grudada no chão.

Exemplo prático: O Paralelogramo
Em vez de recortar, nós apenas entortamos o retângulo em 20 graus para a esquerda (-20deg).

```CSS
/* Entorta a div em 20 graus no eixo X */
transform: skewX(-20deg);
```