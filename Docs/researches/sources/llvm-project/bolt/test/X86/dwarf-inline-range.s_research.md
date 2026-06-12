# Research: sources/llvm-project/bolt/test/X86/dwarf-inline-range.s

## Purpose
This test checks that BOLT updates the DWARF range for an inlined `bar` instance after removing a six-byte NOP instruction.

## Important APIs/Data Structures
The key functions are `_Z3barm` and `main`. Debug data includes `.debug_loc`, `.debug_abbrev`, `.debug_info`, inline subroutine DIEs, and location expressions with `DW_OP_LLVM_convert`.

## Control Flow
`bar` contains an inline assembly `nopw %cs:(%rax,%rax)` and returns `i + 1`. `main` has an inlined copy of that NOP and then returns zero.

## Dependencies
The test depends on system Linux, `%clang++ -gdwarf-4`, `llvm-bolt --update-debug-sections`, `llvm-dwarfdump --verify`, and `FileCheck`.

## Integration Points
It targets BOLT's instruction deletion and debug range update path for inlined subroutine DIEs nested under a parent function.

## Risks
If the inlined range is not shortened with the containing function, `llvm-dwarfdump --verify` reports child ranges outside parent ranges.

## Test/Build Signals
The verifier output must not contain `error: DIE address ranges are not contained in its parent's ranges`.

