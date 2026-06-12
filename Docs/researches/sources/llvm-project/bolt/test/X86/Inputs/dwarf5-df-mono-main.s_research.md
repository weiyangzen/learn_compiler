# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-mono-main.s

## Purpose

This assembly file is the split-DWARF `main.cpp` side of a mixed split/monolithic DWARF v5 BOLT test. It defines globals `x` and `y`, function `use(int *, int *)`, and `main`, while calling the monolithic helper function from a separate object.

## Important APIs/Data Structures

- Text symbols `_Z3usePiS_` and `main` are the code symbols exported by this object.
- Global objects `x` in `.bss` and `y` in `.data` are referenced by address-index location expressions.
- `.debug_info` contains a `DW_TAG_skeleton_unit` with `DW_AT_dwo_name` set to `main.dwo`, plus `DW_AT_low_pc`, `DW_AT_high_pc`, and `DW_AT_addr_base`.
- `.debug_info.dwo` contains the full `DW_TAG_compile_unit`, global variables, base and pointer types, and subprogram DIEs for `use` and `main`.
- `.debug_addr` contains entries for `x`, `y`, `_Z3usePiS_`, and `main`.
- `.debug_gnu_pubnames` and `.debug_gnu_pubtypes` expose public names and types for the split-DWARF CU.

## Control Flow

`use` receives two integer pointers, increments `*x` by `4`, decrements `*y` by `2`, and returns. `main` assigns `argc` into global `x`, assigns `argc + 3` into global `y`, calls `use(&x, &y)`, then calls `_Z6helperii(x, y)` from the helper object and returns its result.

Debug control flow spans both executable and DWO data. The skeleton unit carries the executable-side address table and line table, while the DWO unit describes globals and subprograms using address indices. BOLT must rewrite the DWO file to `main.dwo.dwo` and keep the address indices aligned with the executable's updated `.debug_addr`.

## Dependencies

The fixture depends on split-DWARF generation, DWARF v5 address-index forms, x86-64 non-PIE linking for absolute references in the test, and the helper symbol `_Z6helperii` supplied by `dwarf5-df-mono-helper.s`.

## Integration Points

It is paired with `dwarf5-df-mono-helper.s` in `dwarf5-df-mono-dualcu.test`. Together they exercise BOLT's ability to process one skeleton/DWO CU and one monolithic CU in the same binary, with `--always-convert-to-ranges`, parallel debug processing, and CU batching enabled.

## Risks

The file is sensitive to mismatches between skeleton address indices and DWO-side `DW_AT_low_pc` entries. BOLT can regress by rewriting the split CU but not the monolithic helper, by dropping `DW_OP_addrx` locations for globals, or by failing to convert both `use` and `main` from low/high PC to range-list forms.

## Test/Build Signals

The test checks pre-BOLT skeleton output with low/high PC, post-BOLT skeleton output with `DW_AT_dwo_name` rewritten to `main.dwo.dwo`, and DWO output where `use` and `main` have `DW_AT_ranges`. It also verifies that global variables `x` and `y` retain `DW_OP_addrx` locations in the rewritten DWO.
