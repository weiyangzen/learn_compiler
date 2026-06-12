# Research: sources/llvm-project/lld/test/COFF/Inputs/entry-mangled.ll

## Purpose
Provides an x86_64 Windows IR module with a C++-mangled entry-like symbol.

## Important APIs/Data Structures
Defines function `\01?main@@YAHXZ`, using the `\01` prefix to preserve exact COFF symbol spelling.

## Control Flow
Compilation emits the decorated symbol; linker tests specify or discover it as an entry point.

## Dependencies
Depends on LLVM IR symbol escaping and x86_64 COFF lowering.

## Integration Points
Used by tests for `/entry` handling with MSVC-mangled names.

## Risks
Removing `\01` changes name mangling/decoration. The exact mangled spelling is test-visible.

## Test/Build Signals
Signals include IR compilation and successful entry-point resolution by lld-link.
