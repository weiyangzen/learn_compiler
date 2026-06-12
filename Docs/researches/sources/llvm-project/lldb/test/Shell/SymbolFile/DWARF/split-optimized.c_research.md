# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/split-optimized.c

## Purpose

This Linux DWARF v5 split-DWARF test verifies that the optimized flag is stored and consumed from the DWO compile unit. It checks both raw DWARF emission and LLDB API behavior for `Function::GetIsOptimized()`.

## Important APIs/Data Structures

The source is a trivial `main`, but the important surfaces are `%clang_host -glldb -gdwarf-5 -gpubnames -gsplit-dwarf -O3`, `llvm-dwarfdump` on both `.o` and `.dwo`, and an LLDB Python expression calling `SBDebugger.Create().CreateTarget(...).FindFunctions(...).GetFunction().GetIsOptimized()`.

## Control Flow

The test compiles an optimized split-DWARF object, checks the skeleton object does not contain `DW_AT_APPLE_optimized`, checks the `.dwo` compile unit does contain `DW_AT_APPLE_optimized (true)`, then asks LLDB's API whether `main` is optimized. FileCheck expects `True`.

## Dependencies

It depends on Linux split-DWARF support, Python in LLDB, Clang's `-glldb` optimized attribute emission, DWARF v5 support, `llvm-dwarfdump`, and FileCheck.

## Integration Points

This integrates with LLDB's DWARF attribute reading, function metadata, and SB API exposure. It ensures optimized-state metadata is not lost merely because the full compile unit lives in a DWO file.

## Risks

The risk is reading only the skeleton unit for function metadata, causing LLDB to report unoptimized functions incorrectly. Another risk is compiler emission movement between skeleton and DWO, which would require updating the raw dwarfdump expectations.

## Test and Build Signals

Passing signals are `DWARFDUMP_O-NOT: DW_AT_APPLE_optimized`, `DWARFDUMP_DWO: DW_AT_APPLE_optimized (true)`, and LLDB Python output `True`. The test requires Linux and Python.
