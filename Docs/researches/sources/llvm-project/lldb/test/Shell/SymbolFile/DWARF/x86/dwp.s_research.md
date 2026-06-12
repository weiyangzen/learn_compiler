# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwp.s

## Purpose
This hand-written assembly test validates LLDB support for `.dwp` split-DWARF package data. It checks that variables and functions can be recovered from multiple compile units whose debug information is distributed between a skeleton object and a DWP file.

## Important APIs/data structures
The file emits DWARF sections such as `.debug_abbrev`, `.debug_info`, `.debug_str`, range/location data, GNU DWO attributes, variables named `A`, function `F1`, and an `x` local. Conditional assembly builds the main object and the companion DWP-style object.

## Control flow
`llvm-mc` assembles the main object and DWP object with different `--defsym` values. LLDB reads the main object, resolves `target variable A`, performs `image lookup -v -n F1`, and `lldb-test symbols` dumps symbol information.

## Dependencies
The test depends on `llvm-mc`, `%lldb`, `lldb-test`, `FileCheck`, x86-64 ELF semantics, and LLDB's ability to infer the adjacent `.dwp` package.

## Integration points
It directly probes `SymbolFileDWARF` split-unit lookup, DWO ID matching, address/range resolution, local variable location evaluation, and symbol dumping for package-backed debug info.

## Risks
Because the DWARF is hand-authored, small section-layout mistakes can make failures look like parser regressions. The main behavioral risks are failing to associate skeleton CUs with package CUs or losing variable locations.

## Test/build signals
Expected checks include four typed values for `A`, a compile unit for `1.c`, function `F1` with a narrow address range, and local `x` located in register `RDX`.
