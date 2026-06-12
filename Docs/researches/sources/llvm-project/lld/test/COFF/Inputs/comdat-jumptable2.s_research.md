# Research: sources/llvm-project/lld/test/COFF/Inputs/comdat-jumptable2.s

## Purpose
Provides a COMDAT function that references a jump table in `.rdata`, plus a non-COMDAT caller.

## Important APIs/Data Structures
Defines `comdatfunc` in `.text@comdatfunc` linkonce discard, a `.rdata` jump table with relative tail labels, tail blocks in the COMDAT text section, and `otherfunc` that calls `comdatfunc`.

## Control Flow
Assembler emits relocations between COMDAT code and a jump table; linker tests validate relocation handling when COMDAT sections are selected or discarded.

## Dependencies
Depends on x86_64 assembly, COFF linkonce semantics, and RIP-relative relocations.

## Integration Points
Used by COFF tests for jump-table relocations around COMDAT functions.

## Risks
Moving labels between sections changes relocation ownership. The commented binutils `.linkonce` note indicates cross-assembler compatibility sensitivity.

## Test/Build Signals
Signals include successful assembly and link checks for retained jump-table targets and calls.
