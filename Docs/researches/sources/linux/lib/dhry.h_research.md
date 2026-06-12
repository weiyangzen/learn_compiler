# Research: sources/linux/lib/dhry.h

## Purpose
This header defines the Dhrystone 2.1 benchmark types, shared globals, and function prototypes used by the kernel Dhrystone implementation.

## Important APIs/Data Structures
Key types include `Enumeration`, `One_Thirty`, `One_Fifty`, `Capital_Letter`, `Boolean`, `Str_30`, `Arr_1_Dim`, `Arr_2_Dim`, and `Rec_Type`/`Rec_Pointer`. It declares globals `Int_Glob` and `Ch_1_Glob`, procedures `Proc_6()`, `Proc_7()`, `Proc_8()`, functions `Func_1()`, `Func_2()`, and benchmark entry `dhry(int n)`.

## Control Flow
The header has no runtime control flow. Its long comments describe the benchmark model, measurement assumptions, and expected compilation separation.

## Dependencies
This header is self-contained for type declarations and is included by `dhry_1.c`, `dhry_2.c`, and `dhry_run.c`.

## Integration Points
The implementation files share benchmark globals and prototypes through this header. The module runner calls `dhry()` declared here.

## Risks
Changing type widths, record layout, or prototypes changes the benchmark workload and invalidates comparisons. The original benchmark assumes separate compilation and no procedure merging, which can be affected by kernel build optimizations.

## Test/Build Signals
Signals include successful separate compilation of the Dhrystone source files and benchmark correctness checks in `dhry_1.c` after running `dhry()`.
