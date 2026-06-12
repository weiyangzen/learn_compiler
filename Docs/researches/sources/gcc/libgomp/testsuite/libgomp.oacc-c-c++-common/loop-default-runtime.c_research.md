# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/loop-default-runtime.c

## Purpose
Exercises OpenACC loop partitioning behavior and validates how gangs, workers, vectors, or reductions are assigned. The test turns hardware-partition identifiers into observable integers so loop scheduling decisions become directly checkable from host code.

## Important APIs and Data Structures
The file is minimal and mainly relies on scalar locals, stack arrays, and OpenACC or C runtime entry points rather than custom data structures.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The test records gang/worker/vector coordinates with `__builtin_goacc_parlevel_id`, stores or sums them, and compares the observed layout with a host-computed expectation. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `"loop-default.h"`, `<stdlib.h>`. This translation unit delegates most of its logic to the local helper header `loop-default.h`.

## Integration Points
The test sits at the compiler/runtime boundary: the compiler must assign loop partitioning as requested, and the runtime must expose the resulting gang/worker/vector ids consistently.

## Risks
Expected coordinates assume a specific partitioning policy; backend-specific caps such as reduced worker counts or disabled vector partitioning can legitimately change the observed layout if guards are wrong.

## Test/Build Signals
The pass condition is the usual self-checking run: the program returns successfully only if all invariants hold.
