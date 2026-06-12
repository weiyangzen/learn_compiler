# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-output-dir-same-name-helper.s

## Purpose

This split-DWARF helper fixture tests BOLT output-directory handling when two input DWOs have the same basename. The file defines `foo()` and was manually modified so `DW_AT_dwo_name` uses the partial path `objects/o2/split.dwo`.

## Important APIs/Data Structures

- Text symbol `_Z3foov` implements `int foo() { return 0; }`.
- `.debug_info` contains a DWARF v5 skeleton unit with `DW_AT_comp_dir`, `DW_AT_dwo_name`, `DW_AT_low_pc`, `DW_AT_high_pc`, and `DW_AT_addr_base`.
- `.debug_str` and `.debug_str.dwo` both carry the manually modified `objects/o2/split.dwo` string.
- `.debug_info.dwo` contains the full compile unit, a subprogram DIE for `_Z3foov`/`foo`, and a base type DIE for `int`.
- `.debug_addr`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, and `.debug_line` provide the address, public-name, public-type, and line-table inputs.

## Control Flow

The executable code is deliberately trivial: `foo` sets `%eax` to zero and returns. The test's control flow is mostly in file naming. The skeleton unit points to `objects/o2/split.dwo`, and BOLT must emit a renamed DWO into the requested output directory without colliding with the main object's `objects/o1/split.dwo`.

## Dependencies

This file depends on LLVM MC split-DWARF assembly and BOLT's `--dwarf-output-path` support. It is assembled with `-split-dwarf-file=objects/o2/split.dwo` and linked with a companion object that has the same DWO basename under a different directory.

## Integration Points

The fixture is consumed by `dwarf5-df-output-dir-same-name.test` together with `dwarf5-df-output-dir-same-name-main.s`. It integrates with BOLT's DWO writer, string-offset rewriting, skeleton CU `DW_AT_dwo_name` updates, output-directory creation, and basename collision avoidance.

## Risks

The main risk is collision handling: if BOLT only keys output DWO files by basename, this helper and the main object can overwrite each other. Another risk is stale partial paths remaining in either the executable skeleton CU or the rewritten DWO string table after `--dwarf-output-path` is used.

## Test/Build Signals

The lit test expects BOLT to create DWO files named like `split.dwo0.dwo` and `split.dwo1.dwo` in the target output directory and to rewrite executable `DW_AT_dwo_name` attributes accordingly. It also verifies that BOLT creates the output directory if it does not already exist.
