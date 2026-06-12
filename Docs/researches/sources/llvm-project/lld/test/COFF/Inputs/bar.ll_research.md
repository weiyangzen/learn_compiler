# Research: sources/llvm-project/lld/test/COFF/Inputs/bar.ll

## Purpose
Supplies a simple x86_64 Windows LLVM IR object defining `bar`.

## Important APIs/Data Structures
Declares MSVC-style datalayout/triple and a single `define void @bar()` function.

## Control Flow
The lit pipeline compiles this IR to a COFF object that contributes one external function symbol.

## Dependencies
Depends on LLVM IR parsing and x86_64 COFF code generation.

## Integration Points
Used as a small companion input in archive, symbol resolution, or LTO tests.

## Risks
Changing the target triple or symbol name can break tests expecting Windows x64 COFF and `bar` specifically.

## Test/Build Signals
Signals include successful IR compilation and link tests that reference or inspect `bar`.
