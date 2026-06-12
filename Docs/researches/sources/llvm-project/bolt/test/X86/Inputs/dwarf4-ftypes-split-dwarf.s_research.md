# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-ftypes-split-dwarf.s

## Purpose

This fixture models DWARF v4 split-DWARF output with `-fdebug-types-section`. The source defines two structures, `Foo` and `Foo2`, uses them in `main`, and emits type units in `.debug_types.dwo`. The purpose is to test type-unit preservation, address-table use, and public-type emission for split-DWARF objects that carry type definitions in DWO type sections.

## Important APIs/Data Structures

The only text symbol is `main`. The DWO type section contains two type units with signatures `7448148824980338162` for `Foo` and `5322170643381124694` for `Foo2`. `Foo` has three `char *` members and byte size 24; `Foo2` has two `char *` members and byte size 16.

The skeleton `.debug_info` compile unit contains `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, direct low-PC/high-PC coverage for `main`, and `DW_AT_GNU_addr_base`. The `.debug_info.dwo` compile unit describes `main`, formal parameters, local variables, pointer/base types, and declaration DIEs that reference the two type-unit signatures. The public sections include `main` in `.debug_gnu_pubnames` and `Foo`/`Foo2` in `.debug_gnu_pubtypes`.

## Control Flow

`main` stores its arguments, creates stack slots for the `Foo` and `Foo2` instances, assigns fields from `argv[argc + N]`, then returns zero. The generated instructions are straightforward stack and pointer arithmetic; the important aspect is that the code references both structures enough to force complete type metadata.

The debug control flow links the DWO compile unit's local variables back to type declaration DIEs, then to type units by signature. The skeleton unit supplies the executable address base and the DWO identity.

## Dependencies

The fixture depends on DWARF v4 split-DWARF sections, `.debug_types.dwo`, `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_str_offsets.dwo`, `.debug_line.dwo`, `.debug_addr`, public names/types, and x86-64 ELF assembly. The header comment records `clang++ main.cpp -g2 -gsplit-dwarf=split -gdwarf-4 -fdebug-types-section`.

## Integration Points

This file integrates with tests that checks whether split-DWARF type units survive binary rewriting and whether public type tables still point at the right DIEs. It is also useful for gdb-index or accelerator-table generation because the public type records expose both structure names.

## Risks

Type signatures can be lost or mismatched if a tool rewrites DWO sections without keeping `.debug_types.dwo` and declaration DIEs in sync. Address-table updates can also affect `main` low-PC references in the DWO. Public type offsets are another risk because type units and compile units have different offset spaces.

## Test/Build Signals

Expected validation signals are two `.debug_types.dwo` units, a skeleton DWO name of `main.dwo`, matching DWO IDs between skeleton and DWO compile units, a `.debug_addr` table with the `main` start address, public name `main`, and public types `Foo` and `Foo2`.
