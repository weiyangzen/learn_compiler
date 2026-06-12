# Research: sources/llvm-project/lldb/examples/synthetic/bitfield/program.cpp

## Purpose
This C++ program is a small target for the synthetic bitfield formatter example. It creates chained `MaskedData` values so LLDB can display real fields and computed synthetic results.

## Important APIs and Data Structures
`MaskingOperator` enumerates none, AND, OR, XOR, NAND, and NOR operations. `MaskedData` stores `value`, `mask`, and `oper`, exposes `apply()`, and has setters for each field.

## Control Flow
`main` constructs several `MaskedData` objects. Each subsequent object uses the previous object's `apply()` result as its input value and changes the mask/operator. The return value is the final computed `apply()` result, giving a natural breakpoint target for inspection.

## Dependencies
The program is standalone C++ and defines its own `uint32_t` typedef. It is meant to be compiled with debug information for LLDB.

## Integration Points
It pairs with `example.py`, whose synthetic provider assumes the exact field names `value`, `mask`, and `oper` and the enum integer values declared here.

## Risks
Changing enum order, field names, or integer width requires updating the Python formatter. NAND/NOR use bitwise negation, so fixed-width masking matters when comparing with Python calculations.

## Test/Build Signals
Compile with debug info, run under LLDB, stop at the comment in `main`, import the synthetic provider, and verify children for `data_1` through `data_6`. The final return also checks native `apply()` semantics.
