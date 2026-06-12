# Research: sources/llvm-project/lld/test/COFF/Inputs/hello64.asm

## Purpose
Hand-written MASM x64 hello program that calls `MessageBoxA`, `ExitProcess`, and an ordinal-import placeholder. It exercises lld-link behavior with ml64-style assembly objects and imports.

## Important APIs/Data Structures
Defines extern procedures `ExitProcess`, `MessageBoxA`, and `ImportByOrdinal`, `.data` strings `caption` and `message`, and `main PROC` using the Windows x64 calling convention registers `rcx`, `rdx`, `r8`, and `r9d`.

## Control Flow
Execution reserves shadow space, prepares MessageBox arguments, calls the imported message box, calls process exit, and includes a later call to `ImportByOrdinal` so the object can drive ordinal import resolution in tests.

## Dependencies
Depends on MASM/ml64 syntax, Windows x64 ABI, import libraries or test DLL import definitions, and lld-link support for MS COFF objects.

## Integration Points
Used by hello and import tests that assemble with ml64-compatible tooling or llvm-ml and link with lld-link under Windows-subsystem options.

## Risks
Stack allocation and call sequence are ABI-sensitive. Removing the ordinal call would drop coverage for ordinal import handling.

## Test/Build Signals
Expected signals are successful assembly/link, imports for `MessageBoxA`, `ExitProcess`, and ordinal target, and an executable entry at `main`.

