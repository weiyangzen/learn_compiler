# Research: sources/gcc/libgo/go/debug/dwarf/testdata/cppunsuptypes.cc

## Purpose
This C++ fixture is designed to emit DWARF entries for language features that `debug/dwarf` may not fully support, especially reference types and pointer-to-member types. It gives the reader tests known unsupported or unusual DIE shapes to inspect safely.

## Important APIs/Data Structures
The important structures are the anonymous and named reference aliases (`int &culprit`, `typedef double &dref`), the `hasrefs` aggregate containing references, and `struct CS` used to generate `int CS::*`. Globals like `hr` and functions like `foo` ensure the compiler emits corresponding type information.

## Control Flow
Runtime control flow is trivial: `foo` forms a pointer-to-member, initializes `CS cs`, and returns `cs.*pdm`. The real test flow is compile-time, where `g++ -g -c` produces a DWARF-rich object consumed by Go tests.

## Dependencies
The file depends on a C++ compiler with DWARF support and on C++ reference and pointer-to-member semantics. It has no external library dependencies.

## Integration Points
`debug/dwarf` tests use the resulting object file to verify how the reader handles or rejects unsupported C++ DIE kinds without crashing. This fixture also helps document behavioral gaps between C and C++ debug metadata handling.

## Risks
Compiler versions may encode C++ debug types differently, so expectations tied to exact DIE shape can be brittle. Unsupported-type handling is especially risky because tests need to distinguish acceptable omission from parser bugs.

## Test/Build Signals
The comment explicitly says the file was built with `g++ 7.3` and gives the object-generation command. The combination of globals plus a small member-access function is a clear sign that emitted type metadata, not algorithmic behavior, is the artifact under test.
