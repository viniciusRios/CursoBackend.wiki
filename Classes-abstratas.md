As classes abstratas são as classes que não permitem ser instanciadas, elas sempre serão superclasses. São feitas particularmente para serem modelos de suas classes filhas (subclasses), que por padrão, deverão sobrescrever os métodos dessa classe abstrata para que seja possível a implementação (@Override).

![image](https://user-images.githubusercontent.com/26421990/204059683-d40b1a75-1543-4b99-8008-cc42af6092b8.png)

Diagrama de classe
Classe Abstrata com a palavra chave abstract

Este conceito nos permite declarar métodos sem implementação, ou seja, não fazem nada na classe abstrata, e esses métodos, que também chamaremos de abstratos, forçarão as subclasses a sobrescrevê-los para dar-lhes uma implementação.

Diagrama de classe
Classe Abstrata com a palavra chave abstract

Interfaces
Vimos que com o conceito de herança não podemos utilizar mais de uma superclasse para cada subclasse (herança múltipla - não permitido no Java). Entretando se for necessário "herdar" de mais de uma superclasse podemos utilizar as Interfaces. Sua estrutura é parecida com uma classe POJO ou abstrata, entretanto com algumas particularidades.

Plain Old Java Object ou POJO, são objetos Java que seguem um desenho extremamente simplificado. Um POJO é um JavaBean que segue definições rígidas de estrutura:
Possui um construtor default (padrão - sem argumentos) ou não declarar construtor (assim o compilador Java criara um construtor default automaticamente);
Possui todos os seus atributos, sejam eles tipos primitivos ou objetos, com a visibilidade privada;
Não possui métodos específicos, exceto aqueles que seguem o padrão de getter e setter para seus respectivos atributos.
Fonte: http://www.universidadejava.com.br/java/java-pojo/
Criando uma Interface
As Interfaces obrigam todas as suas classes filhas a implementarem seus métidos, que por padrão, jão são abstratos. Quando utilizamos a palavra chave implements estamos assinando um contrato com a Interface em questão. Veja abaixo:

Diagrama de classe
Interfaces

Veja a utilização das Interfaces abaixo, a subclasse ImpressoraHP herda da superclasse Impressora e implementa as Interfaces ImpressoraMatricial, ImpressoraJatoDeTinta e ImpressoraLaser.

Diagrama de classe
Três Interfaces sendo implementadas na mesma classe