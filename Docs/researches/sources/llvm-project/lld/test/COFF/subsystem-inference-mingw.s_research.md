# Research: sources/llvm-project/lld/test/COFF/subsystem-inference-mingw.s

## Purpose
Validates subsystem and entry-point inference for a MinGW object when no subsystem is explicitly provided. The test captures default behavior expected by GCC/MinGW-style driver invocations.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -lldmingw`, `llvm-readobj --file-headers`, PE `AddressOfEntryPoint`, startup symbol inference, and `IMAGE_SUBSYSTEM_WINDOWS_CUI`.

## Control Flow
A x86_64-windows-gnu object is assembled and linked directly with MinGW mode. No `/subsystem` or `/entry` option is passed, so LLD must infer both, then the file headers are inspected for the expected entry RVA and console subsystem.

## Dependencies
Depends on MinGW startup symbol conventions, entry selection, target triple interpretation, and PE optional-header subsystem emission.

## Integration Points
Covers LLD's MinGW compatibility behavior when build commands omit MSVC-style `/subsystem` and `/entry` settings. It is paired conceptually with weak-external subsystem inference tests for MSVC-style aliases.

## Risks
Wrong inference can produce GUI-vs-console mismatches, point startup at the wrong symbol, or make MinGW links require flags that other linkers infer automatically.

## Test/Build Signals
The header must contain `AddressOfEntryPoint: 0x1001` and `Subsystem: IMAGE_SUBSYSTEM_WINDOWS_CUI (0x3)`.
