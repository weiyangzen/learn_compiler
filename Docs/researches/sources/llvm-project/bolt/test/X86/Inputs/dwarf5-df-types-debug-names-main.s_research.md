# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-types-debug-names-main.s

## Purpose

This split-DWARF main fixture drives BOLT tests for `.debug_names` generation with DWARF v5 type units. It models `main.cpp` with local variables of types `Foo2` and header-defined `Foo2a`, and it includes DWO type units that carry `DW_AT_comp_dir` and `DW_AT_dwo_name`.

## Important APIs/Data Structures

- Text symbol `main` is the only executable function.
- `.debug_info.dwo` contains type units for `Foo2` and `Foo2a`, each with a type signature and type DIE offset.
- The DWO compile unit contains the `main` subprogram, formal parameters `argc` and `argv`, local variables `f2` and `f3`, base types, pointer types, and declaration references to type-unit signatures.
- The skeleton `.debug_info` unit contains `DW_AT_dwo_name`, `DW_AT_low_pc`, `DW_AT_high_pc`, and `DW_AT_addr_base`.
- `.debug_names` indexes the CU's names and type-unit names with `DW_IDX_type_unit`, `DW_IDX_compile_unit`, and `DW_IDX_die_offset` entries.

## Control Flow

The executable `main` creates a frame, stores `argc` and `argv`, returns zero, and does not perform runtime work with the local aggregate variables. The fixture's debug flow is the important part: local variables force the DWO compile unit to reference the `Foo2` and `Foo2a` type units, which BOLT must preserve while rebuilding name indexes.

## Dependencies

This file depends on DWARF v5 split-DWARF type units, debug-name indexing from `-gpubnames`, `.debug_str_offsets.dwo`, `.debug_line.dwo`, `.debug_addr`, and x86-64 ELF assembly. It can be used alone for one-CU debug-name tests or linked with a helper object for multi-CU tests.

## Integration Points

The file is consumed by `dwarf5-df-types-one-cu-debug-names.test`, `dwarf5-df-types-debug-names.test`, `dwarf5-df-types-modify-dwo-name.test`, and `dwarf5-df-types-modify-dwo-name-mixed.test`. It is the main CU used to validate BOLT's handling of foreign TUs, DWO-name rewriting, and `.debug_names` construction.

## Risks

Regressions can arise if BOLT loses a type unit, changes a type signature, writes the wrong `DW_IDX_type_unit`, or fails to update `DW_AT_dwo_name` consistently in the compile unit and type units. The same `Foo2a` type appears in other fixtures, so duplicate handling must be deterministic.

## Test/Build Signals

One-CU tests expect `.debug_names` with one CU, two foreign TUs, and entries for `main`, `Foo2`, `Foo2a`, `int`, and `char`. Two-CU tests expect two CUs, three foreign TUs, and correct compile-unit/type-unit indexing after BOLT rewrites `main.dwo` to `main.dwo.dwo` or to an output-path-specific DWO name.
