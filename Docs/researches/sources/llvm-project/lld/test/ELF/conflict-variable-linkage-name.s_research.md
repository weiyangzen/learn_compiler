# Research: sources/llvm-project/lld/test/ELF/conflict-variable-linkage-name.s

## Purpose
Checks that duplicate variable diagnostics can match DWARF variables by linkage name when the user-facing name differs from the symbol name.

## Important APIs/Data Structures
Uses C++-style variable metadata with `DW_AT_linkage_name`, external flags, declaration file/line, and symbol definitions for mangled/global variable names.

## Control Flow
The object is assembled and linked twice. The failing link's diagnostics are checked for source locations derived from linkage-name-aware DWARF matching rather than only `DW_AT_name`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers duplicate symbol diagnostics for C++ globals and the bridge between ELF symbol names and DWARF variable attributes.

## Risks
Ignoring linkage names can cause lld to miss useful source locations for C++ duplicate data symbols or associate conflicts with unrelated variables.

## Test/Build Signals
The duplicate-symbol output must name the conflicting symbol and include the expected declaration location from the variable DIE.
