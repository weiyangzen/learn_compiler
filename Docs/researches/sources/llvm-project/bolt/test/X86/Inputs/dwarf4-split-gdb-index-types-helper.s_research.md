# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-split-gdb-index-types-helper.s

## Purpose

This fixture is a split-DWARF helper input for gdb-index/type-unit testing. The source defines `Foo2a` with three `char *` fields, `Foo3` with two `char *` fields, creates both in `foo`, and returns zero. Its purpose is to provide split-DWARF `.debug_types.dwo` type units plus public type records for index generation.

## Important APIs/Data Structures

The text symbol is `_Z3foov`. The `.debug_types.dwo` section contains two type units: signature `1175092228111723119` for `Foo2a` and signature `-5451594423976726044` for `Foo3`. The skeleton `.debug_info` compile unit has DWO name `helper.dwo`, DWO ID `8590827077411666803`, low-PC/high-PC coverage for `foo`, and `DW_AT_GNU_addr_base`.

The `.debug_info.dwo` compile unit describes `foo`, locals `f` and `f2`, base type `int`, and declaration-only structure DIEs that reference the two type-unit signatures. Public names include `foo`, while public types include `Foo2a` and `Foo3`.

## Control Flow

`_Z3foov` sets up a frame, returns zero, and exits. Runtime behavior is deliberately minimal; the local variables exist to force the DWO compile unit to reference both type units.

The debug flow links local variables to signature-bearing structure declarations, then to full type definitions in `.debug_types.dwo`. The skeleton contributes address-base and DWO identity for the split-DWARF relationship.

## Dependencies

The fixture depends on DWARF v4 split-DWARF sections, `.debug_types.dwo`, `.debug_info.dwo`, `.debug_str_offsets.dwo`, `.debug_addr`, GNU public name/type sections, and x86-64 ELF assembly. It is part of a larger split gdb-index type test set.

## Integration Points

This file integrates with tests that build or validate gdb indexes from split-DWARF input. It contributes a helper compile unit, function `foo`, and two indexed structure names that must be discoverable despite living in DWO type units.

## Risks

Index generation can miss `Foo2a` or `Foo3` if it ignores `.debug_types.dwo`, or it can emit wrong CU/type mappings if it treats DWO offsets like skeleton offsets. Negative type signatures must be preserved as exact 64-bit values. The address-base relationship must remain valid even though the core test focus is type indexing.

## Test/Build Signals

Expected signals include `helper.dwo`, matching DWO ID values in skeleton and DWO compile units, two `.debug_types.dwo` units, public name `foo`, public types `Foo2a` and `Foo3`, and a `.debug_addr` entry for `.Lfunc_begin0`. These are the primary build and debug-dump indicators.
