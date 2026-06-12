# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_loclists_base.s

## Purpose
This DWARF v5 test checks that LLDB resolves `DW_FORM_loclistx` parameter locations through `DW_AT_loclists_base`.

## Important APIs/Data Structures
The assembly defines code labels around `lookup_loclists`, a `.debug_loclists` table with two offset entries, a compile unit with `DW_AT_loclists_base`, and a formal parameter `x0` whose location form is `loclistx`.

## Control Flow
The object is assembled, LLDB runs `image lookup -v -s lookup_loclists`, and FileCheck expects exactly the variable range corresponding to the first loclist entry.

## Dependencies
It needs DWARF v5-capable `llvm-mc`, LLDB image lookup, and FileCheck.

## Integration Points
The test exercises SymbolFileDWARF's v5 loclist base computation, indexed location-list lookup, and display of valid variable ranges.

## Risks
Off-by-base errors can select the wrong loclist entry or no variable. Because both entries are valid, wrong-index bugs may look like plausible output unless FileCheck excludes extra variables.

## Test and Build Signals
Success is one variable `x0` with range `[0x0, 0x3)` and location `DW_OP_reg0 RAX`, followed by no additional `Variable:` lines.
