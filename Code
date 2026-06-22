package Calculator; //Project

import java.util.Scanner;

public class calculate {

	    public static void main(String[] args) {

	        Scanner sc = new Scanner(System.in);

	        // Input numbers
	        System.out.print("Enter first number: ");
	        int a = sc.nextInt();

	        System.out.print("Enter second number: ");
	        int b = sc.nextInt();

	        // Choose operation
	        System.out.println("Choose Operation:");
	        System.out.println("1. Addition");
	        System.out.println("2. Subtraction");
	        System.out.println("3. Multiplication");
	        System.out.println("4. Division");

	        int choice = sc.nextInt();

	        // Perform operation
	        switch(choice) {

	            case 1:
	                System.out.println("Addition = " + (a + b));
	                break;

	            case 2:
	                System.out.println("Subtraction = " + (a - b));
	                break;

	            case 3:
	                System.out.println("Multiplication = " + (a * b));
	                break;

	            case 4:

	                // Division by zero check
	                if(b == 0) {
	                    System.out.println("Cannot divide by zero");
	                } else {
	                    System.out.println("Division = " + (a / b));
	                }

	                break;

	            default:
	                System.out.println("Invalid Choice");
	        }

	        sc.close();
	    }
	}
