# Semana 01
## Aula 01

Exercícios: Aleatório e lastDigit.

## Aula 02
### Introdução à Análise de Algoritmos

Um algoritmo é um conjunto finito de passos que devem ser seguidos e que atuam sobre um conjunto de dados de entrada para se chegar à solução de um problema. Esses problemas que têm um algoritmo definido são chamados de **problemas computáveis**. Nem sempre um problema computável é tratável, ou seja, os recursos computacionais utilizados são limitados (tempo de processamento e espaço de memória), e portanto, podem impedir a execução de um determinado algoritmo. Por este motivo, é importante notar que um mesmo problema pode ser resolvido por muitos algoritmos diferentes.

###Medindo o Custo de um algoritmo
Para medir o custo de um algoritmo, podem ser usadas duas técnicas:
* Executar o programa em uma máquina real
* Usar um modelo matemático

No primeiro caso, pode-se perceber algumas desvantagens, já que o compilador, o hardware e a quantidade de memória influenciam no tempo obtido. 
Usar um modelo matemático significa analisar o conjunto de operações a serem executadas e atribuir um custo às operações mais relevantes. Desta forma os recursos computacionais são divorciados do algoritmo e assim, o custo é atribuído unicamente às instruções do algoritmo.
Analisar um algoritmo significa estudar o seu comportamento frente a **diferentes tamanhos e valores de entrada**. O que se pretende é estimar a quantidade de passos que o algoritmo deve executar frente a diferentes entradas. Desta forma, consegue-se obter a eficiência de um algoritmo.
Quando se analisa um determinado algoritmo, respostas são obtidas para as seguintes questões:
* Qual é o custo de usar um dado algoritmo para resolver um problema específico?
* Qual é o algoritmo de menor custo possível para resolver um problema particular? 

Exemplo: é possível estimar o número mínimo de comparações necessárias para ordenar n números através de comparações sucessivas?
Quando conseguimos determinar o menor custo possível (limite inferior) para resolver problemas de uma classe, temos a medida da dificuldade inerente para resolver tais problemas. Quando o custo de um algoritmo é igual ao menor custo possível, então chamamos o algoritmo de ótimo. Considerações sobre análise de algoritmos e limite inferior:
* Dado um certo problema P deseja-se descobrir: qual função representa o limite inferior para a resolução deste problema. Ou seja, qualquer que seja o algoritmo escolhido sua função complexidade será equivalente ou pior que o limite inferior.
* Dado um algoritmo A que resolve o problema P, qual função complexidade deste algoritmo? Se a complexidade de A for equivalente em ordem de grandeza ao limite inferior do problema, então, pode-se dizer que o algoritmo A é ótimo.

### Função de Custo ou Função de Complexidade
Chamamos de f(n) a medida de tempo necessária para executar um algoritmo de tamanho n. Tamanho de um algoritmo é o tamanho de entrada do algoritmo que resolve o problema. Exemplos:
 A busca em uma lista de N elementos ou a ordenação de uma lista de N elementos, requerem mais operações à medida que n cresce;
 O cálculo do fatorial de N tem o seu número de operações aumentado com o aumento de N;
 A determinação dos valores da série de Fibonacci envolve uma quantidade de adições proporcional ao valor de N;
É a complexidade de tempo. Neste caso, tempo, não é no sentido horário. É o número de vezes que determinada operação considerada relevante é executada.
Exemplo 1:
Considere o algoritmo para encontrar o maior elemento de um vetor de inteiros A[n], onde n>=1
.
.
.
temp=A[0];
for (i=1;i<n;i++)
if (A[i] > temp)
temp = A[i];
max=temp;
.
.
.
f(n) = n-1, para n>0
Seja f uma função de complexidade tal que f(n) é o número de comparações entre
os elementos de A, se A contiver n elementos. Logo:
Provando que o algoritmo é ótimo:
TEOREMA: Qualquer algoritmo para encontrar o maior elemento de um conjunto
com n elementos, n>0, faz pelo menos n-1 comparações.
PROVA: Cada um dos n-1 elementos tem que ser mostrado, através de
comparações, que é menor do que algum outro elemento. Logo, n-1 comparações
são necessárias.
O custo é uniforme sobre todos os problemas de tamanho n. Já para um algoritmo
de ordenação, por exemplo, isto não ocorre: se os dados de entrada já estiverem
quase ordenados, então o algoritmo pode ter que trabalhar menos.
4. Exercícios
1. Quanto vale k no final do seguinte procedimento?
k  0
para i  1 até n faça
para j  i até n faça
k  k + 1
fim-para
fim-para
para n = 5
5 + 4 + 3 + 2 + 1 = 15
PA com r=-1, soma dos termos de uma PA
2
( ) 1 a a n
S n  

2
(5 1) 5
S 
2
30
S 
S  15
Fórmula genérica para determinar o valor de k
2
(n 1) n
k
 

2
( ) 2 n n
k

 , para qualquer valor de n
2. Quanto vale S no final do seguinte procedimento?
S  0
para i  1 até n faça
para j  1 até i faça
S  S + 1
fim-para
fim-para
para n = 5
1 + 2 + 3 + 4 + 5 = 15
PA com r=1, soma dos termos de uma PA
2
( ) 1 a a n
S n  

2
(1 5) 5
S 
2
30
S 
S  15
Fórmula genérica para determinar o valor de k
2
(n 1) n
k
 

2
( ) 2 n n
k

 , para qualquer valor de n
3. Quanto vale S no final do seguinte procedimento?
S  0
i  n
enquanto i > 0 faça
para j  1 até n faça
S  S + 1
fim-para
i  i – 1
fim-enquanto
4. Quanto vale S1 no final do seguinte procedimento?
S1  0
para i  1 até n/2 faça
para j  1 até n*n faça
S1  S1 + 1
fim-para
fim-para
5. Cenários
 Melhor caso: corresponde ao menor tempo de execução sobre todas as
possíveis entradas de tamanho n. Desta forma, os dados de entrada
favorecem a execução do algoritmo, implicando no menor consumo de tempo
para execução.
 Pior caso: corresponde ao maior tempo de execução sobre todas as entradas
de tamanho n. O custo de um algoritmo no pior caso é o limite superior da
função f(n). Desta forma, os dados de entrada desfavorecem a execução do
algoritmo, implicando no maior consumo de tempo para execução.
 Caso médio (caso esperado): corresponde a média dos tempos de execução
de todas as entradas de tamanho n. Neste caso, leva-se em consideração a
distribuição de probabilidades, onde todas as entradas possíveis são
igualmente possíveis.
Exemplo 2:
PROBLEMA: cada registro contém uma chave única que é utilizada para
recuperar registros do arquivo. Dada uma chave qualquer, o problema consiste em
localizar o registro que contenha esta chave.
SOLUÇÃO: uso da pesquisa sequencial. Seja f uma função de complexidade tal
que f(n) é o número de vezes que a chave de consulta é comparada com a chave
de cada registro.
MELHOR CASO: o registro procurado é o primeiro a ser consultado
f (n)  1
PIOR CASO: o registro procurado é o último a ser consultado, ou não está
presente no arquivo
f (n)  n
CASO MÉDIO: considerando que toda pesquisa recupera um registro e que não
existe pesquisa sem sucesso, temos: pi como a probabilidade de que o i-ésimo
registro seja procurado, e considerando que para recuperar o i-ésimo registro são
necessárias i comparações. pi = 1/n (todo registro tem a mesma possibilidade de
se acessado)
1 2 3 n f (n)  1.p  2.p  3.p  .... n.p
(1 2 3 ... )
1
( ) n
n
f n     
)
2
( 1).
(
1
( )
n n
n
f n


2
1
( )


n
f n
Exemplo 3:
Algoritmo para encontrar o maior e o menor elemento de um vetor A[n], N>=1
.
.
.
max=A[0];
min=A[0];
for (i=1;i<n;i++)
{ if (A[i]>max)
max=A[i];
if (A[i]<min)
min=A[i];
}
.
.
.
f(n) = número de comparações entre os elementos de A
f(n) = 2. (n-1)
para n>0 e para o pior, melhor e caso médio
Exemplo 3.1:
Algoritmo para encontrar o maior e o menor elemento de um vetor A[n], N>=1
(melhorado)
.
.
.
max=A[0];
min=A[0];
for (i=1;i<n;i++)
{ if (A[i]>max)
max=A[i];
else
if (A[i]<min)
min=A[i];
}
.
.
.
MELHOR CASO: quando os elementos de A estão em ordem crescente
f(n) = n – 1
PIOR CASO: quando os elementos de A estão em ordem decrescente
f(n) = 2. (n –1)
CASO MÉDIO: quando A[i] > max a metade das vezes
f(n) = (3n –3) / 2
TABELA COMPARATIVA
Melhor caso
Pior caso
Caso Médio
Exemplo 3
2. (n-1)
2. (n-1)
2. (n-1)
Exemplo 3.1
n-1
2. (n-1)
(3n –3) / 2
Para se conhecer o limite inferior de uma classe de algoritmos, deve-se fazer com que o algoritmo trabalhe o máximo, aumentando n para valores bastante significativos.
6. ANÁLISE ASSINTÓTICA
Ao ver uma expressão com n+10 ou n2 +1, a maioria das pessoas pensa automaticamente em valores pequenos de n. A análise de algoritmos faz exatamente o contrário: ignora valores pequenos e concentra-se nos valores enormes de n.
Para valores enormes de n, as funções n2, (3/2)n2, 999 n2 , n2/1000, n2 + 100n crescem com a mesma velocidade e portanto, são todas equivalentes. Esse tipo de matemática, interessada em valores enormes de n, é chamada de assintótica. Essas funções pertencem a mesma ordem e, portanto, são equivalentes.
A escolha do algoritmo não é um fator crítico para problemas de tamanho pequeno. O comportamento assintótico de f(n) representa o limite do comportamento do custo quando n cresce. O crescimento assintótico de f(n) representa a velocidade com que a função tende a infinito.
“É mais importante saber que o número de operações executadas num algoritmo dobra, se dobrarmos o valor de n, do que saber que para n igual a 100 são executadas 100 operações.”
Como as equações que descrevem o comportamento de um dado algoritmo A podem ser muito complexas, várias simplificações podem ser aplicadas. Desta forma, uma expressão exata para a função complexidade f(n) pode não ser encontrada, entretanto, talvez seja possível determinar limitantes para f(n), ou seja:
f’(n) <f(n) <f’’ (n)
Usualmente é utilizada a notação O (Big O) para denotar essa função. Dizemos que a função f(n) é O(g(n)), ou seja, para valores suficientemente grandes de n, a função f(n) não será maior que g(n).
Ao dizermos que uma função de complexidade f(n) é da ordem n2 , queremos dizer que as duas funções f(n) e n2 tendem a infinito com a mesma velocidade.
f(n) = O(n2)
A análise assintótica permite comparar funções complexidades f(n) de diferentes algoritmos, agrupando-as em classes de equivalência. Logo, dado um problema P que possua uma coleção de algoritmos {A} que o resolvem, é possível escolher aqueles que sejam mais eficientes com base na determinação de suas funções complexidade. Ou seja, a análise assintótica é a simplificação matemática que viabiliza a análise de algoritmos.
PRINCIPAIS CLASSES DE COMPORTAMENTO
f(n) = O(1)
Complexidade Constante, ou seja, o uso do algoritmo independe do tamanho de n. As instruções do algoritmo são executadas um número fixo de vezes
f(n) = O(n)
Complexidade Linear, ou seja, se o valor de n dobrar, o número de operações também irá dobrar
f(n) = O(n2)
Complexidade Quadrática, ou seja, se n dobrar, o tempo irá quadruplicar.
f(n) = O(log n)
Complexidade Logarítmica, ou seja, se n dobrar, o número de operações irá aumentar de uma constante.
f(n) = O(n log n)
Complexidade n log n, ou seja, se n dobrar, o número de operações ultrapassa o dobro do tempo de n
f(n) = O(2n)
Complexidade Exponencial, ou seja, se n dobrar, o número de operações é elevado ao quadrado
f(n) = O(n3)
Complexidade Cúbica, ou seja, se n dobrar o tempo de execução será multiplicado por 8
Exemplo
Algoritmo que manipule n=105 ou 100.000
Considerando que 1 operação básica leva 1 microssegundo, e que 1 microssegundo = 10-6 segundo
Ordem de Complexidade Tempo consumido
O (log n) 0,00002 segundo
O(n) 0,1 segundo
O(n log n) 2 segundos
O(n2) 3 horas
O(n3) 32 anos
O(2n) séculos
TABELA COMPARATIVA
Função de Custo
n=10
n=20
n=30
n=40
n=50
n=60
n
0,00001 seg
0,00002 seg
0,00003 seg
0,00004 seg
0,00005 seg
0,00006 seg
n2
0,0001 seg
0,0004 seg
0,0009 seg
0,0016 seg
0,0025 seg
0,0036 seg
n3
0,001 seg
0,008 seg
0,027 seg
0,064 seg
0,125 seg
0,216 seg
2n
0,001 seg
1 min
17 min
12,7 dias
35,7 anos
366 sec
1 seg = 1000000 instruções

laço dentro de laço é sempre ao quadrao. 3, ao cubo.

### Analise assintótica
classes de comportamento.