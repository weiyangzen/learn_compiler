# Research: sources/llvm-project/bolt/test/X86/cfi-instrs-count.s

## Purpose
This test verifies that BOLT reads DWARF exception CFI information and annotates the disassembled CFG with the expected CFI instruction count.

## Important APIs/Data Structures
The important symbols are `main` and `_Z7catchitv`. `_Z7catchitv` contains prologue/epilogue CFI, saved `%rbx` and `%r12`, exception landing pads, and calls to C++ EH runtime functions.

## Control Flow
`main` prints, calls `_Z7catchitv`, and returns. `_Z7catchitv` calls `_Z5raisev`, branches to normal exit or landing pads, begins and ends a catch, and resumes unwinding as needed.

## Dependencies
The test depends on `llvm-mc`, `%clang`, `llvm-bolt --print-cfg`, C++ ABI EH symbols through PLT calls, and `FileCheck`.

## Integration Points
It exercises BOLT CFG construction with exception edges and the association of parsed CFI records with a binary function.

## Risks
Missing or reordered CFI records can break unwinding; incorrect function-boundary or landing-pad handling could attach CFI to the wrong block.

## Test/Build Signals
`--print-cfg` must report `CFI Instrs  : 6` for `_Z7catchitv` and list the six expected DWARF CFI operations.

