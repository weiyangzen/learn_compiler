# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-mono-helper.s

## Purpose

This assembly file is the monolithic DWARF v5 helper CU for a BOLT test that mixes split DWARF and non-split DWARF in one linked executable. It represents `helper.cpp`, defining global variables `z` and `d` plus `helper(int, int)`, so BOLT can validate that ordinary `.debug_info` CUs are updated correctly beside split-DWARF skeleton/DWO CUs.

## Important APIs/Data Structures

- Function symbol `_Z6helperii` updates globals `z` and `d`, then returns their product.
- Global objects `z` and `d` are emitted in `.bss`.
- `.debug_info` contains a regular `DW_TAG_compile_unit`, not a skeleton unit.
- The CU contains `DW_TAG_variable` DIEs for `z` and `d`, a `DW_TAG_base_type` for `int`, a `DW_TAG_subprogram` for `helper`, and formal parameter DIEs for `z_` and `d_`.
- `.debug_addr` includes address entries for `z`, `d`, and `.Lfunc_begin0`; location expressions use address-index forms.
- `.debug_str_offsets`, `.debug_str`, and `.debug_line` provide DWARF v5 string and line-table support.

## Control Flow

`helper` stores its two integer arguments on the stack, adds the first argument into global `z`, adds the second argument into global `d`, multiplies the updated globals, and returns. The function is a single contiguous text range.

The debug flow is monolithic: all type, variable, subprogram, parameter, line, string, and address-table information lives in the main object rather than in a DWO file. When BOLT rewrites debug sections, it must convert the CU's low/high PC representation to ranges and preserve global variable address-index expressions.

## Dependencies

This file depends on x86-64 ELF assembly and DWARF v5 forms such as `DW_FORM_addrx`, `DW_FORM_strx1`, `DW_FORM_sec_offset`, and `DW_FORM_exprloc`. The associated test assembles it with `llvm-mc` without `-split-dwarf-file`, links it with a split-DWARF main object, and runs BOLT with `--always-convert-to-ranges`.

## Integration Points

The fixture is used by `dwarf5-df-mono-dualcu.test` alongside `dwarf5-df-mono-main.s`. It integrates with BOLT's mixed-CU handling by providing the non-split compile unit that should remain in the executable while the main CU's full debug info is rewritten through DWO output.

## Risks

The primary risk is that BOLT could apply split-DWARF assumptions to a monolithic CU, losing variable locations or address-table entries for `z` and `d`. Another risk is incorrect conversion of `DW_AT_low_pc`/`DW_AT_high_pc` into ranges when `--always-convert-to-ranges` is enabled.

## Test/Build Signals

The lit test expects pre-BOLT output to show a normal `DW_TAG_compile_unit` with low/high PC and post-BOLT output to show a range-list based compile unit for `helper.cpp`. It also checks that variable DIEs for `z` and `d` still contain `DW_OP_addrx` locations and that the helper subprogram receives an updated `DW_AT_ranges` entry.
