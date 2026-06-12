# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/regression/priority_queue_binary_heap-62045.cc

## Purpose
This testsuite file exercises the behavior implemented in `priority_queue_binary_heap-62045.cc`.

## Important APIs/Data Structures
- `__gnu_pbds::priority_queue<int, less, __gnu_pbds::binary_heap_tag>`
- `priority_queue<int, less, __gnu_pbds::binary_heap_tag>`
- `VERIFY`

## Control Flow
The regression constructs a binary-heap priority queue, instruments the comparator through a global counter, resets that counter before a push, and verifies the operation does not perform an unexpectedly large number of comparisons.

## Dependencies
- `ext/pb_ds/priority_queue.hpp`
- `testsuite_hooks.h`

## Integration Points
These files sit on the PBDS regression layer rather than the example layer. They integrate either with shared randomized harness headers under `regression/` or with DejaGNU hooks in `testsuite_hooks.h`, so failures here usually indicate a contract drift between PBDS containers and the common regression infrastructure.

## Risks
Randomized regression drivers depend on external harness helpers for operation generation and oracle checking, so the file alone does not document every exercised operation. Fixed regressions are narrower and may only guard the exact bug shape they encode.

## Test/Build Signals
Test/build signals come from `dg-do`, `dg-require-*`, timeout, and simulator-specific option directives plus the return value from `rand_regression_test()` or `VERIFY` checks in fixed regressions. DejaGNU directives present include: { dg-require-normal-mode "" }.
