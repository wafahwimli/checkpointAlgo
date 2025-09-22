// Problem 1
ALGORITHM ALGO_CHECKPOINT_Linear_Data_Structures
VAR
    set1 : ARRAY[0..3] OF INTEGER;
    set2 : ARRAY[0..4] OF INTEGER;
    i, j, n1, n2, found, sumDistinct : INTEGER;
BEGIN
    set1 := {3, 1, 7, 9};
    set2 := {2, 4, 1, 9, 3};
    n1 := 4;   //-- size of set1
    n2 := 5;   //-- size of set2
    sumDistinct := 0;

    // -- Step 1: elements in set1 but not in set2
    FOR i FROM 0 TO n1-1 DO
        found := 0;
        FOR j FROM 0 TO n2-1 DO
            IF set1[i] = set2[j] THEN
                found := 1;
                BREAK;
            END_IF
        END_FOR
        IF found = 0 THEN
            sumDistinct := sumDistinct + set1[i];
        END_IF
    END_FOR

    // -- Step 2: elements in set2 but not in set1
    FOR i FROM 0 TO n2-1 DO
        found := 0;
        FOR j FROM 0 TO n1-1 DO
            IF set2[i] = set1[j] THEN
                found := 1;
                BREAK;
            END_IF
        END_FOR
        IF found = 0 THEN
            sumDistinct := sumDistinct + set2[i];
        END_IF
    END_FOR

    WRITE("Sum of distinct elements = ", sumDistinct);
END


//****this is a Procedure****
PROCEDURE dotProduct(vec1, vec2)
VAR
    ps,i :INTEGER; 
BEGIN
    ps := 0 ;
FOR i FROM 0 TO (n-1) STEP 1  DO
    ps := ps + vec1[i] * vec2[i];
END_FOR
    Write ('Dot Product = ',ps);
END
//End Of Procedure
//=============================
//=============================

//****This is a Function****
FUNCTION dotProduct(vect_A, vect_B) : INTEGER
VAR
    ps,i :INTEGER; 
BEGIN
    ps :=0 ;
    FOR i FROM 0 TO (n-1) STEP 1  DO
        Ps := Ps + vect_A[i] * vect_B[i];
     END_FOR
        dotProduct:= Ps;
    RETURN value ;
END
//End Of Function
//=============================
//=============================
ALGORITHM ALGO_CHECKPOINT_
VAR
 n: INTEGER;
 var Tab1 :ARRAY[0..3] OF INTEGER;
 var TAb2 :ARRAY[0..3] OF INTEGER;
BEGIN
 Tab1 : { -5, 2, 3 }; 
 Tab2 : { 2, 3, 4 }; 
 n := 3;
 Write("Dot Product ");
 Write("Dot Product = ", dotProduct(Tab1, Tab2, n));
 END