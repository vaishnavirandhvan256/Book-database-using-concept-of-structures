# Book-database-using-concept-of-structures



#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct book {
    char book_name[50];
    int register_no;
    float price;
};

int main() {
    struct book B[100];
    int n = 0, choice, i, j;
    int search_no;
    struct book temp;

    while (1) {
        printf("\n---------- MENU ----------\n");
        printf("1. Add Book\n");
        printf("2. Display Books\n");
        printf("3. Sort Books (by Register No)\n");
        printf("4. Search Book (by Register No)\n");
        printf("5. Exit\n");
        printf("---------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: {
                int count;
                printf("\nHow many books you want to add?\n ans: ");
                scanf("%d", &count);
                for (i = 0; i < count; i++) {
                    printf("\nEnter Book Name: ");
                    scanf(" %[^\n]", B[n].book_name);
                    printf("Enter Register No: ");
                    scanf("%d", &B[n].register_no);
                    printf("Enter Book Price: ");
                    scanf("%f", &B[n].price);
                    n++;
                }
                printf("\nBooks added successfully!\n");
                break;
            }

            case 2:
                if (n == 0)
                    printf("\nNo books added yet!\n");
                else {
                    printf("\n---- Book Details ----\n");
                    for (i = 0; i < n; i++) {
                        printf("Book Name: %s\n", B[i].book_name);
                        printf("Register No: %d\n", B[i].register_no);
                        printf("Price: %.2f\n\n", B[i].price);
                    }
                }
                break;

            case 3:
                if (n == 0)
                    printf("\nNo books to sort!\n");
                else {
                    for (i = 0; i < n - 1; i++) {
                        for (j = i + 1; j < n; j++) {
                            if (B[i].register_no > B[j].register_no) {
                                temp = B[i];
                                B[i] = B[j];
                                B[j] = temp;
                            }
                        }
                    }
                    
                    printf("\n---- Sorted Book List ----\n");
                    for (i = 0; i < n; i++) {
                        printf("Book Name: %s\n", B[i].book_name);
                        printf("Register No: %d\n", B[i].register_no);
                        printf("Price: %.2f\n\n", B[i].price);
                    }
                }
                break;

            case 4:
                if (n == 0)
                    printf("\nNo books to search!\n");
                else {
                    printf("\nEnter Register No to search: ");
                    scanf("%d", &search_no);
                    int found = 0;
                    for (i = 0; i < n; i++) {
                        if (B[i].register_no == search_no) {
                            printf("\nBook Found!\n");
                            printf("Book Name: %s\n", B[i].book_name);
                            printf("Register No: %d\n", B[i].register_no);
                            printf("Price: %.2f\n", B[i].price);
                            found = 1;
                            break;
                        }
                    }
                    if (!found)
                        printf("\nBook not found!\n");
                }
                break;

            case 5:
                printf("\n---------THANK YOU----------\n");
                return 0;

            default:
                printf("\nInvalid choice! Please try again.\n");
        }
    }

    return 0;
}

