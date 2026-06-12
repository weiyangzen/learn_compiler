# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-do.h

## Purpose
`canonicalize-do.h` declares the parser-level DO loop canonicalization pass that rewrites labeled DO ranges into structured `DoConstruct` nodes.

## Important APIs/data structures
The exported API is `bool CanonicalizeDo(Program &program)` in namespace `Fortran::parser`. The header forward-declares `struct Program`.

## Control flow
The header contains no implementation, but its comment states the transformation contract: a `LabelDo` followed by executable constructs, possibly logically nested, becomes an explicitly nested `DoConstruct`.

## Dependencies
Only include guards and a parser `Program` forward declaration are present.

## Integration points
Semantic setup code includes this header to normalize loops before OpenACC/OpenMP canonicalization and semantic checking.

## Risks
Because the declaration is in `Fortran::parser` while the file is located under `lib/Semantics`, call sites need to use the parser namespace. The header does not express that it should precede ACC/OMP canonicalization.

## Test/build signals
Compilation catches namespace/signature drift. Behavioral coverage belongs to `canonicalize-do.cpp` tests for labeled DO transformations.
