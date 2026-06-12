# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-64-3.c

## Purpose
Baseline counterpart to the other 64-lane tests, confirming that a `vector_length(64)` kernel with worker/vector loops is otherwise accepted without extra warnings or forced failure.

## Important APIs/Data Structures
Contains only a simple OpenACC parallel region with nested `worker` and `vector` loops and no data movement. There are no helper functions or runtime API calls.

## Control Flow
`main` launches the empty loop nest and returns `0`. The file deliberately minimizes computation so that only launch legality is under test.

## Dependencies
Depends on general OpenACC support for `vector_length(64)` and worker/vector loop nesting. Unlike the neighboring tests, it has no target-specific directives in the file itself.

## Integration Points
Provides a control case for geometry handling: if this file fails while the warning/failure variants behave as expected, the issue is likely in basic 64-lane support rather than resource validation paths.

## Risks
Because the loop body is empty, some codegen or scheduling regressions may be optimized away and remain invisible. Its value is mainly in confirming that launch setup itself does not reject the geometry.

## Test/Build Signals
There are no explicit `dg-output` or dump checks. Success is simply normal completion without warnings promoted to errors or runtime failure.
