# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-subprogram-single-ranges-main.s

## Purpose
This fixture tests a DWARF v4 subprogram that uses `DW_AT_ranges` even though the machine code for the function is contiguous. It is a reduced version of a basic-block-section-like debug layout without physically splitting the function.

## Important APIs/Data Structures
The runtime API consists of `_Z7doStuffi` and `main`. Important debug structures are the CU DIE with a `.debug_ranges` reference, the `doStuff` DIE with a separate `.debug_ranges` reference, the `main` DIE with `DW_AT_low_pc`/`DW_AT_high_pc`, formal parameter DIEs, and type DIEs for `int`, pointer, and const-qualified pointer forms.

## Control Flow
`doStuff(int)` executes a normal if/then pattern: compare the argument with zero, optionally increment the stack slot, then return. `main` stores its parameters, calls `_Z7doStuffi`, and returns. The debug flow differs from the code flow because the contiguous `doStuff` body is still described through a range list.

## Dependencies
The fixture depends on DWARF v4 `.debug_ranges` and section-offset attributes, plus x86-64 CFI and line directives. It uses function sections `.text._Z7doStuffi` and `.text.main`, so consumers must not assume a single `.text` range for the CU.

## Integration Points
BOLT can use this input to verify that range-list rewriting handles a one-entry range list without special-casing it away. It also touches function-section discovery, line-table association, and preservation of C++ linkage names for `_Z7doStuffi`.

## Risks
Single-entry range lists are easy to convert incorrectly into low/high PC attributes or to omit as redundant. That would reduce coverage of the code path that updates `.debug_ranges`. Another risk is incorrectly using CU-level ranges as the subprogram range when the offsets are distinct.

## Test/Build Signals
Expected signals are successful assembly, `.debug_ranges` entries for both CU and `doStuff`, and a post-BOLT dwarfdump where the subprogram still has a valid range-list attribute. The runtime code is too small to be a meaningful behavioral test; debug structural validity is the main signal.
