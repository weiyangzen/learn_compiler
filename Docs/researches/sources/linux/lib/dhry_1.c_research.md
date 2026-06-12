# Research: sources/linux/lib/dhry_1.c

## Purpose
This file contains the main Dhrystone benchmark loop and several local procedures corresponding to part of the original Dhrystone package. It measures Dhrystones per second for a requested iteration count.

## Important APIs/Data Structures
The exported function is `int dhry(int n)`. Shared globals defined here are `Int_Glob` and `Ch_1_Glob`; file-local state includes `Ptr_Glob`, `Next_Ptr_Glob`, `Bool_Glob`, `Ch_2_Glob`, `Arr_1_Glob`, and `Arr_2_Glob`. Local procedures `Proc_1()` through `Proc_5()` exercise record, pointer, scalar, and global operations.

## Control Flow
`dhry()` allocates two records, initializes global and local benchmark state, starts a timer, and runs the classic Dhrystone loop `n` times. Each iteration calls `Proc_5()`, `Proc_4()`, `Func_2()`, `Proc_7()`, `Proc_8()`, `Proc_1()`, `Func_1()`, and `Proc_2()` in the expected benchmark pattern. After timing, it checks final variable values, frees records, returns `-EAGAIN` when the run was shorter than two seconds, or returns Dhrystones per second.

## Dependencies
The file depends on `dhry.h`, kernel timekeeping, slab allocation, string helpers, errno values, and printk debug/error logging.

## Integration Points
`dhry_run.c` calls `dhry()` from a module parameter or module initialization path. `dhry_2.c` supplies cross-file procedures and functions used inside the benchmark loop.

## Risks
Too few iterations produce unstable timing and intentionally return `-EAGAIN`. Allocation uses `GFP_ATOMIC`, so allocation failure returns `-ENOMEM`. Compiler optimization can alter synthetic benchmark meaning; final value checks are present to catch some invalid transformations.

## Test/Build Signals
Signals include successful compilation with `dhry_2.c`, running with enough iterations to exceed two seconds, no final-value failure logs, and a nonnegative Dhrystones-per-second result.
