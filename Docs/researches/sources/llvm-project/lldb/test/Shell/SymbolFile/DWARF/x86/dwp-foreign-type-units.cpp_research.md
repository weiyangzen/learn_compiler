# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwp-foreign-type-units.cpp

## Purpose
This C++ test verifies LLDB behavior when a DWP package contains type units from multiple object files, including types foreign to the main queried compile unit. It compares no-DWP and DWP ordering cases.

## Important APIs/Data Structures
The source conditionally emits a variant translation unit. Important generated structures are DWARF v5 split-DWARF `.dwo` files, type units from `-fdebug-types-section`, `.debug_names` from `-gpubnames`, and a merged `.dwp` generated in two input orders.

## Control Flow
Two objects are compiled and linked. LLDB first runs type lookups with no DWP, then `llvm-dwp` creates a package with `main.dwo` first and LLDB repeats lookups, then recreates the package with `foo.dwo` first and repeats again. Types checked include `IntegerType`, `FloatType`, and `CustomType`.

## Dependencies
Requires `lld`. Depends on clang, lld, `llvm-dwp`, LLDB, and FileCheck.

## Integration Points
This integrates DWP package creation order, foreign type-unit lookup, `.debug_names`, and LLDB type lookup across split compile units.

## Risks
Risks include only searching the current CU's type units, making lookup dependent on DWP contribution order, or returning stale results from a previous package layout.

## Test and Build Signals
Passing is defined by the `NODWP`, `DWPMAIN`, and `DWPFOO` check prefixes for all three type lookup commands.
