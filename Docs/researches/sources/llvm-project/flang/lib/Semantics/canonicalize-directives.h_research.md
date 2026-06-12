# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-directives.h

## Purpose
`canonicalize-directives.h` declares the generic compiler-directive canonicalization entry point.

## Important APIs/data structures
The single exported function is `bool CanonicalizeDirectives(parser::Messages &messages, parser::Program &program)`. It forward-declares `parser::Program` and `parser::Messages`.

## Control flow
No implementation flow lives here. The signature communicates in-place mutation of a program parse tree, diagnostics through `parser::Messages`, and a Boolean success result based on fatal diagnostics.

## Dependencies
The header has only namespace forward declarations and include guards.

## Integration points
Semantic pipeline code uses this header to run compiler-directive normalization before later semantic checks.

## Risks
Callers must know the correct ordering relative to parser construction and other canonicalization passes; the header does not encode those sequencing requirements.

## Test/build signals
Compilation verifies declaration/definition consistency. Behavioral coverage is provided by tests of `canonicalize-directives.cpp`.
