# Research: sources/llvm-project/libcxx/test/benchmarks/GenerateInput.h

## Purpose
Supplies deterministic random and patterned input generation utilities for libc++ benchmarks.

## Important APIs/Data Structures
Defines seeded random-engine helpers, random char/integer/float/string functions, sorted/reverse/duplicate/pipe-organ input builders, C-string views, `Generate<T>` traits, and `random_different_from`.

## Control Flow
Functions allocate vectors, reserve capacity where useful, and fill using deterministic random distributions or structured loops. Specialized `Generate` traits provide cheap, expensive, arbitrary, and random values for integral, floating, and string types.

## Dependencies
Uses algorithms, concepts, random, strings, vectors, initializer lists, and numeric limits through standard headers.

## Integration Points
Included by many libc++ benchmark sources to create reproducible inputs.

## Risks
The global deterministic engine means benchmark ordering can affect generated sequences. Static storage in C-string input generation controls pointer lifetime. Full-range floating generation may create extreme values.

## Test/Build Signals
Signals include C++20 benchmark compilation, deterministic benchmark data, and no dangling C-string use by callers.
