# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/dwp-str-offsets-dwarf64-dwp.yaml

## Purpose
This YAML fixture defines a synthetic DWP-style ELF object containing DWARF64 string offsets. It is used to test LLDB's handling of `.debug_str_offsets.dwo` in split debug packages.

## Important APIs/Data Structures
The ELF is `ET_REL` x86_64 and contains `.debug_abbrev.dwo`, `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_info.dwo`, and `.debug_cu_index`. The string-offset section starts with DWARF64-style length encoding.

## Control Flow
There is no runtime control flow. `yaml2obj` creates a DWP-like object, and LLDB uses the CU index to find DWO sections and resolve string references.

## Dependencies
It depends on `yaml2obj` ELF support and LLDB's split-DWARF/DWP reader. It pairs with an executable fixture that references the DWO package.

## Integration Points
It integrates with DWARF tests for `.dwp` lookup, compile-unit index parsing, and string-offset table interpretation in DWARF64 form.

## Risks
Binary section contents are hex encoded and tightly coupled. An incorrect length, index, or section contribution offset can make LLDB reject the DWP or resolve wrong strings.

## Test and Build Signals
Success is indicated by LLDB resolving strings and types from the DWP package without string-offset errors.
