# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-dualcu-main.s

## Purpose
This main fixture is the O0 counterpart for the dual-CU DWARF v5 test. It models `use(int *, int *)`, globals `x` and `y`, and `main` calling helper, providing straightforward stack-based debug information for comparison with optimized loclist cases.

## Important APIs/Data Structures
The code symbols are `_Z3usePiS_` and `main`; data symbols are `x` and `y`; `_Z6helperii` is an external callee. The split-DWARF sections define a skeleton unit, a DWO compile unit, address and string-offset tables, line information, and DIEs for global variables, formal parameters, `use`, `main`, and a declaration for `helper`.

## Control Flow
`_Z3usePiS_` saves pointer arguments on the stack, updates `*x += 4`, updates `*y -= 2`, and returns. `main` saves `argc` and `argv`, assigns `x = argc`, assigns `y = argc + 3`, calls `_Z3usePiS_(&x, &y)`, then loads `x` and `y` and calls `_Z6helperii`.

## Dependencies
The fixture depends on x86-64 O0 code generation, ELF globals, C++ symbol mangling, DWARF v5 split-DWARF sections, and an external definition of `_Z6helperii` from the helper fixture. It does not depend on optimized loclists.

## Integration Points
It links with `dwarf5-df-dualcu-helper.s` to form a multi-CU executable. The test surface includes cross-CU function calls, separate globals per CU, split-DWARF skeleton units, and address tables that BOLT must rewrite consistently.

## Risks
The fixture's low/high PC spans cover both `_Z3usePiS_` and `main`, so changing function order or inserting code between them can affect CU range assumptions. The helper call name must stay aligned with the helper fixture. Debug DIE offsets and address-table indexes are fragile under manual edits.

## Test/Build Signals
The comments record clang-to-LLVM followed by `llc -O0`. Useful signals are successful assembly, defined `_Z3usePiS_`, `main`, `x`, and `y`, a relocatable call to `_Z6helperii`, and BOLT output that preserves both CUs' debug ranges and line information.
