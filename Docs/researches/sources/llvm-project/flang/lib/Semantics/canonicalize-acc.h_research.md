# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-acc.h

## Purpose
`canonicalize-acc.h` declares the OpenACC parse-tree canonicalization entry point.

## Important APIs/data structures
The header forward-declares `parser::Program` and `parser::Messages`, then declares `bool CanonicalizeAcc(parser::Messages &messages, parser::Program &program)`.

## Control flow
No implementation flow is present in the header. The signature indicates that the pass mutates a parsed program and reports diagnostics through `parser::Messages`, returning whether fatal errors are absent.

## Dependencies
The header has only forward declarations and include guards, keeping consumers independent of full parser definitions unless they call the implementation.

## Integration points
Semantic pipeline code includes this header to invoke OpenACC canonicalization before OpenACC structural checking and later semantic processing.

## Risks
The minimal declaration hides the ordering assumption documented in the `.cpp`: callers must still run DO canonicalization first for loop-associated constructs to be structured correctly.

## Test/build signals
Compilation catches signature mismatches. Behavioral tests are attached to `canonicalize-acc.cpp` and downstream OpenACC checker tests.
