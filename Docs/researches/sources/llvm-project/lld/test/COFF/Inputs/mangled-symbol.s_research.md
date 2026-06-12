# Research: sources/llvm-project/lld/test/COFF/Inputs/mangled-symbol.s

## Purpose
Defines a C++-mangled MSVC symbol `?f@@YAHXZ` in assembly. It tests lld and assembler handling of quoted decorated names.

## Important APIs/Data Structures
Uses `.def`, storage class/type metadata, `.global "?f@@YAHXZ"`, label `"?f@@YAHXZ"`, and `retq $0`.

## Control Flow
The assembler emits an external function symbol with MSVC mangling. lld resolves references or entry/export specifications that use the exact decorated name.

## Dependencies
Depends on COFF `.def` directives, quoted symbol support in the assembler, and MSVC C++ name decoration semantics.

## Integration Points
Used by tests for `/entry`, exports, undefined-symbol diagnostics, or symbol lookup involving mangled C++ names.

## Risks
Unquoting or demangling the name in the fixture would change the actual COFF symbol. `retq $0` is x86-64-specific.

## Test/Build Signals
Expected signals are symbol table output containing `?f@@YAHXZ` and successful resolution of exact decorated references.

