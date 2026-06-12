# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-dualcu-helper.s

## Purpose
This helper split-DWARF fixture is one side of a dual-CU test. It defines globals `z` and `d` plus `_Z6helperii`, using unoptimized code and simple stack-based parameter locations.

## Important APIs/data structures
The executable exports `_Z6helperii`, `z`, and `d`. The skeleton CU identifies `helper.dwo` with DWO ID `9133088002243470176` and an address table containing `z`, `d`, and `.Lfunc_begin0`. The DWO CU describes global variables, `int`, the `helper` subprogram, and parameters `z_` and `d_` located at frame-base offsets.

## Control flow
`helper` builds a frame, stores both parameters on the stack, updates global `z`, updates global `d`, multiplies the two globals, restores the frame, and returns. The instruction sequence is deliberately stable and easy to map back to source lines.

## Dependencies
The file depends on split-DWARF v4 GNU forms and on the main dual-CU object calling `_Z6helperii`. Since it is unoptimized, it depends less on location-list machinery and more on correct frame-base expression preservation.

## Integration points
Together with `dwarf4-df-dualcu-main.s`, this file verifies that BOLT can process multiple split-DWARF CUs and multiple DWO files in one linked binary. Its globals are also referenced by address-indexed location expressions in the helper DWO.

## Risks
The DWO ID and `.debug_addr` ordering are fragile because the skeleton CU and DWO unit must stay paired. The unoptimized frame-base locations are also sensitive to prologue/epilogue rewriting; if BOLT changes frame setup metadata without preserving CFA/debug state, parameter locations can become misleading.

## Test/build signals
Expected signals are clean assembly, a skeleton CU naming `helper.dwo`, matching DWO ID in `.debug_info.dwo`, address-table entries for `z`, `d`, and the helper function, and a valid `helper` DIE with two parameter locations.
