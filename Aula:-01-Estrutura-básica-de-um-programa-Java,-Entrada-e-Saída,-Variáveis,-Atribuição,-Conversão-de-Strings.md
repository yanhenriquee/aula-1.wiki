1.
public class Solucao1a {
    public static void main(String[] args) {
        String palavra1 = "timao";
        String palavra2 = "yuri";
        String palavra3 = "alberto";

        System.out.println(palavra3 + " " + palavra2 + " " + palavra1);
    }
}


2.
public class Solucao1b {
    public static void main(String[] args) {
        int numero = 12; // Exemplo de número digitado

        System.out.println("O valor do número digitado é: " + numero);
    }
}


3.
public class Solucao1c {
    public static void main(String[] args) {
        int dia = 28;   // Exemplo de dia
        int mes = 01;   // Exemplo de mês
        int ano = 2003; // Exemplo de ano

        System.out.println(dia + "/" + mes + "/" + ano);
    }
}


4.
public class Solucao1d {
    public static void main(String[] args) {
        double peso = 80.3; // Exemplo de peso digitado

        System.out.println("O peso informado foi " + peso + " kg.");
    }
}


5.
public class Solucao1e {
    public static void main(String[] args) {
        char[] caracteres = {'v', 'a', 'i', ' ', 'c', 'o', 'r', 'i', 'n', 't', 'i','a', 'n', 's'};
        StringBuilder palavra = new StringBuilder();

        for (char c : caracteres) {
            palavra.append(c);
        }

        System.out.println(palavra.toString());
    }
}


6.
public class Solucao1f {
    public static void main(String[] args) {
        char milhar = '1';  // Exemplo de milhar
        char centena = '2'; // Exemplo de centena
        char dezena = '3';  // Exemplo de dezena
        char unidade = '4'; // Exemplo de unidade

        String numero = "" + milhar + centena + dezena + unidade;
        System.out.println(numero);
    }
}

