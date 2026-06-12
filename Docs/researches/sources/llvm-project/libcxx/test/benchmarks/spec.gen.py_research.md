# Research: sources/llvm-project/libcxx/test/benchmarks/spec.gen.py

## Purpose
`spec.gen.py` generates libc++ lit test fragments that run eligible SPEC CPU benchmarks through `utils/run-spec-benchmark`.

## Important APIs/Data Structures
Important APIs/data structures are `pathlib.Path`, JSON benchmark-set loading, `spec_benchmarks`, `no_fortran`, and emitted `RUN:` lines for each benchmark shell test.

## Control Flow
The script reads the temporary SPEC directory substitution, loads intrate and fprate C++ benchmark sets plus the no-Fortran set, intersects them, then prints one generated lit subtest per remaining benchmark.

## Dependencies
Direct dependencies are Python `json`, `pathlib`, `sys`, `%{spec_dir}`, `%{temp}`, and the libc++ utility runner path embedded in the generated command.

## Integration Points
It integrates external SPEC benchmark execution into the libc++ benchmark test suite when the `enable-spec-benchmarks` feature is present.

## Risks
Risks include missing SPEC set files, JSON schema drift, non-deterministic set iteration order, and environment-specific benchmark toolchain failures.

## Test/Build Signals
Signals are none, successful Python execution, and generated `RUN:` lines that invoke `run-spec-benchmark` with compiler and link substitutions.
