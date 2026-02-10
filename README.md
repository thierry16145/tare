# 📚 Lista de Exercícios em Kotlin – Operadores

Repositório contendo exercícios desenvolvidos em **Kotlin**, com foco em lógica de programação, entrada, processamento e saída de dados.

---

## ✅ Exercício 1 – Diferença entre dois números

```kotlin
fun main() {
    print("Digite o primeiro número: ")
    val n1 = readLine()!!.toDouble()

    print("Digite o segundo número: ")
    val n2 = readLine()!!.toDouble()

    val diferenca = n1 - n2
    println("Diferença: $diferenca")
}
```

---

## ✅ Exercício 2 – Nome completo

```kotlin
fun main() {
    print("Digite seu nome: ")
    val nome = readLine()

    print("Digite seu sobrenome: ")
    val sobrenome = readLine()

    println("Nome completo: $nome $sobrenome")
}
```

---

## ✅ Exercício 3 – Operações matemáticas

```kotlin
fun main() {
    print("Digite o primeiro número: ")
    val a = readLine()!!.toDouble()

    print("Digite o segundo número: ")
    val b = readLine()!!.toDouble()

    println("Soma: ${a + b}")
    println("Subtração: ${a - b}")
    println("Multiplicação: ${a * b}")
    println("Divisão: ${a / b}")
}
```

---

## ✅ Exercício 4 – Área do quadrado

```kotlin
fun main() {
    print("Digite o lado do quadrado: ")
    val lado = readLine()!!.toDouble()

    val area = lado * lado
    println("Área do quadrado: $area")
}
```

---

## ✅ Exercício 5 – Área do triângulo

```kotlin
fun main() {
    print("Digite a base: ")
    val base = readLine()!!.toDouble()

    print("Digite a altura: ")
    val altura = readLine()!!.toDouble()

    val area = (base * altura) / 2
    println("Área do triângulo: $area")
}
```

---

## ✅ Exercício 6 – Cálculo do IMC

```kotlin
fun main() {
    print("Digite seu peso (kg): ")
    val peso = readLine()!!.toDouble()

    print("Digite sua altura (m): ")
    val altura = readLine()!!.toDouble()

    val imc = peso / (altura * altura)
    println("Seu IMC é: %.2f".format(imc))
}
```

---

## ✅ Exercício 7 – Idade em anos, meses e dias

```kotlin
fun main() {
    print("Digite sua idade em dias: ")
    val dias = readLine()!!.toInt()

    val anos = dias / 365
    val meses = (dias % 365) / 30
    val restoDias = (dias % 365) % 30

    println("$anos anos, $meses meses e $restoDias dias")
}
```

---

## ✅ Exercício 8 – Média do aluno

```kotlin
fun main() {
    val notas = DoubleArray(3)

    for (i in 0..2) {
        print("Digite a nota ${i + 1}: ")
        notas[i] = readLine()!!.toDouble()
    }

    val media = notas.average()
    println("Média final: $media")
}
```

---

## ✅ Exercício 9 – Conversão de segundos

```kotlin
fun main() {
    print("Digite o tempo em segundos: ")
    val total = readLine()!!.toInt()

    val horas = total / 3600
    val minutos = (total % 3600) / 60
    val segundos = total % 60

    println("$horas h $minutos min $segundos s")
}
```

---

## ✅ Exercício 10 – Distância entre dois pontos

```kotlin
import kotlin.math.sqrt
import kotlin.math.pow

fun main() {
    print("Digite x1: ")
    val x1 = readLine()!!.toDouble()

    print("Digite y1: ")
    val y1 = readLine()!!.toDouble()

    print("Digite x2: ")
    val x2 = readLine()!!.toDouble()

    print("Digite y2: ")
    val y2 = readLine()!!.toDouble()

    val distancia = sqrt((x2 - x1).pow(2) + (y2 - y1).pow(2))
    println("Distância: $distancia")
}
```

---

## ✅ Exercício 11 – Cálculo de expressão

```kotlin
fun main() {
    print("Digite A: ")
    val a = readLine()!!.toDouble()

    print("Digite B: ")
    val b = readLine()!!.toDouble()

    print("Digite C: ")
    val c = readLine()!!.toDouble()

    val resultado = (a + b) * c
    println("Resultado: $resultado")
}
```

---

## ✅ Exercício 12 – Custo ao consumidor de um carro

```kotlin
fun main() {
    print("Digite o custo de fábrica: ")
    val custo = readLine()!!.toDouble()

    val total = custo + (custo * 0.28) + (custo * 0.45)
    println("Custo ao consumidor: $total")
}
```

---

## ✅ Exercício 13 – Sistema de equações lineares

```kotlin
fun main() {
    print("Digite a: ")
    val a = readLine()!!.toDouble()
    print("Digite b: ")
    val b = readLine()!!.toDouble()
    print("Digite c: ")
    val c = readLine()!!.toDouble()
    print("Digite d: ")
    val d = readLine()!!.toDouble()
    print("Digite e: ")
    val e = readLine()!!.toDouble()
    print("Digite f: ")
    val f = readLine()!!.toDouble()

    val x = (c * e - b * f) / (a * e - b * d)
    val y = (a * f - c * d) / (a * e - b * d)

    println("x = $x")
    println("y = $y")
}
```

---

## ✅ Exercício 14 – Novo salário (25%)

```kotlin
fun main() {
    print("Digite o salário atual: ")
    val salario = readLine()!!.toDouble()

    val novo = salario * 1.25
    println("Novo salário: $novo")
}
```

---

## ✅ Exercício 15 – Reajuste salarial com percentual

```kotlin
fun main() {
    print("Digite o salário atual: ")
    val salario = readLine()!!.toDouble()

    print("Digite o percentual de aumento: ")
    val percentual = readLine()!!.toDouble()

    val novo = salario + (salario * percentual / 100)
    println("Novo salário: $novo")
}
```

---

## ✅ Exercício 16 – Idade completa

```kotlin
fun main() {
    print("Ano de nascimento: ")
    val nascimento = readLine()!!.toInt()

    print("Ano atual: ")
    val atual = readLine()!!.toInt()

    val anos = atual - nascimento

    println("Anos: $anos")
    println("Meses: ${anos * 12}")
    println("Dias: ${anos * 365}")
    println("Semanas: ${anos * 52}")
}
```

---

## ✅ Exercício 17 – Ração dos gatos

```kotlin
fun main() {
    print("Peso do saco (kg): ")
    val saco = readLine()!!.toDouble() * 1000

    print("Ração diária por gato (g): ")
    val racao = readLine()!!.toDouble()

    val restante = saco - (racao * 2 * 5)
    println("Restará $restante gramas de ração.")
}
```

---

## ✅ Exercício 18 – Troca de valores

```kotlin
fun main() {
    print("Digite A: ")
    var a = readLine()!!.toInt()

    print("Digite B: ")
    var b = readLine()!!.toInt()

    val temp = a
    a = b
    b = temp

    println("A = $a | B = $b")
}
```

---

## ✅ Exercício 19 – Volume de caixa retangular

```kotlin
fun main() {
    print("Comprimento: ")
    val c = readLine()!!.toDouble()

    print("Largura: ")
    val l = readLine()!!.toDouble()

    print("Altura: ")
    val a = readLine()!!.toDouble()

    val volume = c * l * a
    println("Volume: $volume")
}
```

---

## ✅ Exercício 20 – Quadrado da diferença

```kotlin
import kotlin.math.pow

fun main() {
    print("Digite A: ")
    val a = readLine()!!.toDouble()

    print("Digite B: ")
    val b = readLine()!!.toDouble()

    val resultado = (a - b).pow(2)
    println("Resultado: $resultado")
}
```

---

## ✅ Exercício 21 – Conversão dólar para real

```kotlin
fun main() {
    print("Cotação do dólar: ")
    val cotacao = readLine()!!.toDouble()

    print("Valor em dólar: ")
    val dolar = readLine()!!.toDouble()

    println("Valor em reais: R$ ${dolar * cotacao}")
}
```

---

## ✅ Exercício 22 – Quadrado da soma de três valores

```kotlin
import kotlin.math.pow

fun main() {
    print("Digite A: ")
    val a = readLine()!!.toDouble()

    print("Digite B: ")
    val b = readLine()!!.toDouble()

    print("Digite C: ")
    val c = readLine()!!.toDouble()

    val resultado = (a + b + c).pow(2)
    println("Resultado: $resultado")
}
```

---

## ✅ Exercício 23 – Quatro operações (reais)

```kotlin
fun main() {
    print("Digite A: ")
    val a = readLine()!!.toDouble()

    print("Digite B: ")
    val b = readLine()!!.toDouble()

    println("Soma: ${a + b}")
    println("Subtração: ${a - b}")
    println("Multiplicação: ${a * b}")
    println("Divisão: ${a / b}")
}
```

---

## ✅ Exercício 24 – Volume da esfera

```kotlin
import kotlin.math.pow

fun main() {
    print("Digite o raio: ")
    val raio = readLine()!!.toDouble()

    val volume = (4.0 / 3.0) * 3.14159 * raio.pow(3)
    println("Volume da esfera: $volume")
}
```

---

## ✅ Exercício 25 – Antecessor e sucessor

```kotlin
fun main() {
    print("Digite um número inteiro: ")
    val num = readLine()!!.toInt()

    println("Antecessor: ${num - 1}")
    println("Sucessor: ${num + 1}")
}
```

---
