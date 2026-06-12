# Research: sources/llvm-project/clang-tools-extra/clangd/benchmarks/IndexBenchmark.cpp

## Purpose
`IndexBenchmark.cpp` benchmarks clangd symbol index implementations. It compares fuzzy-find query performance for memory and Dex indexes and measures Dex build time from a serialized index file.

## Important APIs/data structures
Global `IndexFilename` and `RequestsFilename` hold command-line inputs. `buildMem` and `buildDex` call `loadIndex` with `UseDex` false or true. `extractQueriesFromLogs` parses a JSON array of serialized `FuzzyFindRequest` objects. Benchmarks are `memQueries`, `dexQueries`, and `dexBuild`.

## Control flow
`main` requires an index file and a JSON request file, shifts benchmark arguments, initializes Google Benchmark, and runs selected benchmarks. Query benchmarks build the chosen index once, parse requests once, and then repeatedly issue `fuzzyFind` calls with an empty callback. `dexBuild` rebuilds Dex every iteration.

## Dependencies
The file depends on index serialization, Dex index implementation, benchmark library, LLVM JSON/memory buffer/error/path support, and clangd index request deserialization through `fromJSON`.

## Integration points
The target is declared by `clangd/benchmarks/CMakeLists.txt`. It is a maintainer tool for comparing index query and construction costs using real serialized index and request-log inputs.

## Risks
The benchmark exits the process on malformed inputs, missing files, or JSON decoding failures. Query callbacks discard symbols, so measurements exclude downstream result processing. Request realism depends entirely on the supplied `requests.json`. Global filename state makes this a single-process benchmark tool rather than a reusable library.

## Test/build signals
Build success requires index serialization, Dex, JSON conversion, and benchmark APIs. Runtime validation requires invoking the binary with `global-symbol-index.dex requests.json`; benchmark output then reports query/build timing.
