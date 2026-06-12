# Research: sources/llvm-project/lld/test/COFF/Inputs/machine-x86.yaml

## Purpose
Minimal I386 COFF object defining `_main`. It is used to test x86 machine detection and incompatibility with x64 inputs.

## Important APIs/Data Structures
Uses `header.Machine: IMAGE_FILE_MACHINE_I386`, one `.text` section, static `.text` section symbol, and external `_main`.

## Control Flow
The linker reads the object's I386 machine type, infers or validates an x86 link, and exposes `_main` with x86 COFF name decoration.

## Dependencies
Depends on COFF machine parsing, x86 symbol decoration conventions, and lld `/machine` compatibility checks.

## Integration Points
Companion to `machine-x64.yaml` for architecture mismatch tests.

## Risks
Using undecorated `main` would reduce x86-specific coverage. Changing the machine type would make it redundant with the x64 fixture.

## Test/Build Signals
Expected signals include successful x86 link when appropriate and clear incompatible-machine diagnostics when mixed with AMD64.

