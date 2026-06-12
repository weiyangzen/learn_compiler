# Research: sources/llvm-project/lld/test/COFF/Inputs/constant-import.s

## Purpose
Provides an i386-style assembly object importing a constant export and exporting local `_Data`.

## Important APIs/Data Structures
Defines `__DllMainCRTStartup@12`, data symbol `_Data` containing `.long ___CFConstantStringClassReference`, and `.drectve` text `-export:_Data`.

## Control Flow
Assembler emits a data relocation to the imported constant and a directive section; linker tests use it to validate constant import/export interactions.

## Dependencies
Depends on COFF assembly directives, stdcall-decorated startup naming, and `.drectve` parsing.

## Integration Points
Pairs with constant-export tests and PE import-table handling.

## Risks
Leading underscore and triple-specific decoration are important. Removing `.drectve` changes exported symbols.

## Test/Build Signals
Signals include assembly success and linker checks for `_Data` export and constant reference resolution.
