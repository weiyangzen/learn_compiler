# Research: sources/llvm-project/lld/test/COFF/Inputs/empty.yaml

## Purpose
Defines a tiny i386 COFF object with `.text`, empty `.data`, empty `.bss`, feature symbol, and `_main`.

## Important APIs/Data Structures
Contains `IMAGE_FILE_MACHINE_I386`, executable `.text` bytes `31C0C3`, empty initialized/uninitialized sections, section definition symbols, `@feat.00`, and external `_main`.

## Control Flow
`yaml2obj` creates a minimal object suitable for basic link tests where an entry function returns zero.

## Dependencies
Depends on COFF YAML and i386 symbol decoration conventions.

## Integration Points
Used by many COFF tests needing a small valid object without compiling source.

## Risks
Despite the name, the file is not empty; tests may depend on all three sections. Changing machine type or `_main` spelling alters linker defaults.

## Test/Build Signals
Signals are YAML conversion and successful basic executable links or section inspections.
