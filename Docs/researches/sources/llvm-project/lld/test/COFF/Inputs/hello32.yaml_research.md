# Research: sources/llvm-project/lld/test/COFF/Inputs/hello32.yaml

## Purpose
Represents a 32-bit COFF object for a small Windows GUI-style hello program. It supplies code, string data, stdcall imports, and a decorated entry symbol for x86 link tests.

## Important APIs/Data Structures
Important structures include `IMAGE_FILE_MACHINE_I386`, `.text` and `.data` sections, relocations to `_MessageBoxA@16`, `_ExitProcess@4`, `message`, and `caption`, plus symbols `_main@0` and `@feat.00`.

## Control Flow
The linker resolves the decorated x86 imports and local data references, lays out code/data, and uses `_main@0` as a possible entry point in tests. Relocations bind instruction operands to imports and data labels.

## Dependencies
Depends on x86 COFF relocation semantics, stdcall symbol decoration, import libraries for kernel32/user32 in full tests, and yaml2obj conversion.

## Integration Points
Used by COFF hello/import/subsystem tests as a 32-bit counterpart to hand-written 64-bit assembly fixtures.

## Risks
Changing decoration, relocation offsets, or the `@feat.00` absolute symbol can alter x86-specific behavior. The section bytecode is opaque and must remain consistent with relocation locations.

## Test/Build Signals
Successful tests link a 32-bit image, resolve `_MessageBoxA@16` and `_ExitProcess@4`, and show expected entry/data symbols in readobj output.

