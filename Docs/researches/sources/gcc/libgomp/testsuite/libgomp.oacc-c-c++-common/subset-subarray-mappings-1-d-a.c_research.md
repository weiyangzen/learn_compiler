# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/subset-subarray-mappings-1-d-a.c

## Purpose
Acts as a thin test configuration wrapper for the shared subset-subarray mapping test body. This variant selects directive-based mapping operations and array-backed storage.

## Important APIs/Data Structures
The file itself only contributes preprocessor configuration through `dg-additional-options` and includes `subset-subarray-mappings-1-r-p.c`. The included body supplies all OpenACC APIs, callbacks, and assertions.

## Control Flow
Compilation defines `OPENACC_DIRECTIVES` and `ARRAYS`, then textually includes the common test implementation. As a result, execution flow is the `main` and helper sequence from the included file, specialized for stack arrays and pragma-managed mappings.

## Dependencies
Depends entirely on the included common test file plus the OpenACC testsuite harness. It also inherits the `ACC_MEM_SHARED=1` skip condition.

## Integration Points
This wrapper is part of a matrix of four front-end variants that reuse one core body to compare runtime-API vs directive behavior and pointer vs array mapping semantics.

## Risks
Because the file is only a wrapper, any accidental divergence in preprocessor flags would silently change which code paths the shared body exercises. Debugging failures requires reading the included implementation, not this file alone.

## Test/Build Signals
The build signal is the pair of `dg-additional-options` lines selecting directives and arrays. Successful execution means the shared body's assertions pass under that specialization.
