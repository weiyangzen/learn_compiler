# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-split-dwarf-no-address-helper.s

## Purpose

This fixture is a manually modified DWARF v4 split-DWARF helper object whose debug information removes low-PC/high-PC and base-address metadata in selected places. The source-level function `helper(int i)` returns `++i`. Its purpose is to test split-DWARF handling when a DWO has useful subprogram metadata but lacks normal address attributes for the helper body.

## Important APIs/Data Structures

The text symbol is `_Z6helperi`. The skeleton `.debug_info` compile unit contains a statement list, compilation directory, GNU pubnames marker, DWO name, and DWO ID, but the file header states that low-PC/high-PC and base-address data have been manually removed. The `.debug_info.dwo` unit describes the helper compile unit, the `helper` subprogram, the formal parameter `i`, and base type `int`.

The `.debug_addr` section still exists, but the skeleton lacks the usual `DW_AT_GNU_addr_base` path visible in many neighboring split-DWARF fixtures. Public names include `helper`, and public types include `int`.

## Control Flow

`_Z6helperi` stores the integer argument, increments it in memory, loads it into `%eax`, and returns. The debug flow is simpler than the runtime flow because the key condition is missing address metadata rather than complex DIE hierarchy.

## Dependencies

The fixture depends on DWARF v4 split-DWARF sections, GNU DWO attributes, `.debug_info.dwo`, `.debug_abbrev.dwo`, string-offset sections, public name/type sections, `.debug_addr`, and x86-64 ELF assembly. It is intended to be used with a main fixture that has addressable split-DWARF metadata and calls this helper.

## Integration Points

This file integrates with tests that verify a binary optimizer or DWARF reader can tolerate split-DWARF units without address attributes. It contributes the external helper symbol and DWO identity for cross-object calls.

## Risks

Tools may assume every split-DWARF skeleton has `DW_AT_low_pc`, `DW_AT_high_pc`, or `DW_AT_GNU_addr_base`. That assumption can cause crashes or dropped compile units for this fixture. Another risk is generating invalid addresses during rewrite by inventing a base where the input intentionally has none.

## Test/Build Signals

Expected signals are the header comment noting manual removal, an `_Z6helperi` symbol, a skeleton DWO name of `helper.dwo`, a DWO ID, public name `helper`, and no normal skeleton low-PC/high-PC/base-address attributes. The file should assemble and remain usable as an address-missing split-DWARF input.
