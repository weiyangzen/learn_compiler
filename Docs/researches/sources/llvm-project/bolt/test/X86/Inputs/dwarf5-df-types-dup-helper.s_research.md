# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-types-dup-helper.s

## Purpose

This helper fixture is a DWARF v5 split-DWARF type-unit input used to test duplicate type handling and mixed DWO-name metadata. It defines `foo`, global `fooint`, local `Foo2Int`, and header type `Foo2a`, but unlike the debug-names helper variant, its type units omit `DW_AT_comp_dir` and `DW_AT_dwo_name`.

## Important APIs/Data Structures

- Text symbol `_Z3foov` implements `foo`.
- Global object `fooint` is emitted in `.bss`.
- `.debug_info.dwo` contains type units for `Foo2Int` and `Foo2a`, identified by type signatures.
- The DWO compile unit contains `fooint`, `_Z3foov`, local variables `fint` and `f`, base types, pointer types, and `DW_AT_signature` references to the type units.
- `.debug_str_offsets.dwo` includes helper-side strings but preserves the older layout without type-unit `DW_AT_comp_dir`/`DW_AT_dwo_name` attributes.
- `.debug_addr` provides addresses for `fooint` and `_Z3foov`.

## Control Flow

The function body returns zero. Debug control flow drives the test: BOLT reads helper type units lacking DWO-name metadata, merges or emits them alongside main-file type units, and must avoid manufacturing type-unit `DW_AT_dwo_name` attributes where the input type units did not have them.

## Dependencies

The fixture depends on DWARF v5 split DWARF, type-unit signatures, string-offset tables, and BOLT's ability to read DWO or DWP inputs. It is assembled as `helper.dwo` and linked with main fixtures that may contain overlapping type signatures.

## Integration Points

This file is used by `dwarf5-df-types-dup-dwp-input.test` with `dwarf5-df-types-dup-main.s` and by `dwarf5-df-types-modify-dwo-name-mixed.test` with `dwarf5-df-types-debug-names-main.s`. It exercises BOLT's DWP input handling, duplicate TU output, and mixed metadata policy for type-unit DWO names.

## Risks

The central risk is over-normalization: BOLT must update compile-unit DWO names while preserving the absence of `DW_AT_comp_dir` and `DW_AT_dwo_name` on this file's type units. Duplicate type signatures also create risk of dropped TUs, extra TUs, or type declarations pointing at the wrong signature.

## Test/Build Signals

The mixed-name test expects helper type units not to gain `DW_AT_dwo_name` or output-path `DW_AT_comp_dir` attributes. The DWP-input test expects rewritten `helper.dwo.dwo` output to contain all relevant type signatures plus a single compile unit with the helper DWO ID, proving BOLT handled duplicate type units from the `.dwp` input.
