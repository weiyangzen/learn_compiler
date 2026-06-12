# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/LoopConvertCheck.cpp

## Purpose
Implements `modernize-loop-convert`, converting eligible index, iterator, reverse-iterator, and pseudo-array `for` loops to range-based `for` loops.

## Important APIs/data structures
Specializes option mappings for `Confidence::Level` and `VariableNamer::NamingStyle`. Defines matcher node names, begin/end/size name sets, `IteratorCallKind`, `ContainerCall`, and `RangeDescriptor`. It uses `TUTrackingInfo`, `ForLoopIndexUseVisitor`, `ComponentFinderASTVisitor`, `DependencyFinderASTVisitor`, `VariableNamer`, and `IncludeInserter`.

## Control flow
Matcher factories find array loops from zero to bound, iterator loops from begin/end pairs, reverse iterators when enabled, and pseudo-array loops using `size`/`length`. `check` determines the loop kind, rejects unconvertible forms, finds the container, verifies index usage, lowers confidence for risky patterns, computes qualifiers/range text, rejects dependencies on variables declared inside the loop, and calls `doConversion`. Conversion reuses alias declarations when possible, otherwise replaces each indexed/dereferenced use, chooses value/ref/const-ref/rvalue-ref element type, constructs the range-for header, and optionally inserts a reverse-range include.

## Dependencies
Depends on clang AST matchers, lexer source ranges, language options, source manager, LLVM containers, `LoopConvertUtils.h`, and `../utils/IncludeInserter.h`.

## Integration points
The header exposes user options: copy-size threshold, minimum confidence, naming style, include style, C++20 reverse ranges, and custom reverse range function/header.

## Risks
Semantic preservation is difficult: container identity, iterator dereference type, alias removal, lambda captures, address-taking, side effects in container expressions, and local dependencies all affect correctness. Confidence gating is central.

## Test/build signals
Tests should cover all loop kinds, confidence thresholds, alias reuse, structured bindings, const and by-value dereference, pointer containers, reverse ranges, include insertion, nested converted loops, and failure cases with unsafe index uses.
