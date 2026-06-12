# Research: sources/linux/lib/dhry_2.c

## Purpose
This file provides the second group of Dhrystone procedures and functions used by the benchmark loop in `dhry_1.c`.

## Important APIs/Data Structures
The externally visible functions are `Proc_6()`, `Proc_7()`, `Proc_8()`, `Func_1()`, and `Func_2()`. The local helper `Func_3()` checks an `Enumeration`. The functions operate on Dhrystone typedefs, global `Int_Glob`, global `Ch_1_Glob`, arrays, strings, and enum values declared in `dhry.h`.

## Control Flow
`Proc_6()` sets an enum output based on `Func_3()` and a switch. `Proc_7()` performs a small arithmetic assignment through a reference parameter. `Proc_8()` updates array positions and sets `Int_Glob`. `Func_1()` compares two characters and can update `Ch_1_Glob`. `Func_2()` performs the benchmark string/character comparison sequence and returns a Boolean result.

## Dependencies
The file depends on `dhry.h` and kernel string comparison helpers.

## Integration Points
`dhry_1.c` calls every exported function here during benchmark setup or the timed loop. The separate file preserves the Dhrystone compilation model described in `dhry.h`.

## Risks
Changing branch behavior or simplifying functions can invalidate the benchmark distribution. Some comments describe expected execution paths; if globals or inputs change, those expectations and final checks can diverge.

## Test/Build Signals
Signals include successful linkage with `dhry_1.c`, final Dhrystone variable checks passing, and stable benchmark output for fixed iteration counts.
