# Research: sources/llvm-project/lld/test/COFF/Inputs/armnt-executable.s

## Purpose
Provides the assembly source equivalent of a minimal ARM Thumb `mainCRTStartup` function.

## Important APIs/Data Structures
Defines `.syntax unified`, `.thumb`, `.text`, COFF `.def` metadata, global `mainCRTStartup`, `.thumb_func`, and body `bx lr`.

## Control Flow
The assembler emits a COFF ARM object whose startup symbol returns immediately; linker tests use it as a simple executable entry.

## Dependencies
Depends on LLVM MC ARM/Thumb assembly and COFF directive support.

## Integration Points
Pairs with the YAML object fixture and tests ARMNT linking paths.

## Risks
Removing `.thumb_func` or `.def` metadata can alter symbol type or entry interpretation. Alignment must keep the function correctly encoded.

## Test/Build Signals
Signals include successful `llvm-mc` assembly and linker tests for ARM executable creation.
