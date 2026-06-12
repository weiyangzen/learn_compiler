# Research: sources/llvm-project/lld/test/COFF/Inputs/conflict.ll

## Purpose
Supplies an x86_64 Windows IR module defining `foo` for conflict or duplicate symbol tests.

## Important APIs/Data Structures
Declares MSVC datalayout/triple and defines `void @foo()`.

## Control Flow
Compiled to a COFF object that provides a regular external `foo` definition; tests link it with another provider to trigger conflict behavior.

## Dependencies
Depends on LLVM IR and x86_64 COFF code generation.

## Integration Points
Integrated into duplicate symbol, archive conflict, or LTO conflict test cases.

## Risks
Renaming `foo` removes the conflict. Target triple must remain COFF to exercise lld-link semantics.

## Test/Build Signals
Signals are IR compilation and expected linker diagnostics about symbol conflicts.
