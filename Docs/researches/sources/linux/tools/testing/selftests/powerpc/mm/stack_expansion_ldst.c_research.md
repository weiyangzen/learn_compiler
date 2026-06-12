# Research: sources/linux/tools/testing/selftests/powerpc/mm/stack_expansion_ldst.c

## Purpose
Tests stack expansion behavior when load/store instructions access addresses near or beyond the current stack boundary.

## Important APIs/Data Structures
Defines size macros, `consume_stack()`, `search_proc_maps()`, `child()`, `test_one()`, `test_one_type()`, `test()`, and `main()`. It includes conditional main handling for build variants.

## Control Flow
The test configures stack limits, forks child cases, consumes stack to known depths, performs load/store probes around expansion boundaries, searches `/proc` maps for stack layout, and checks child exit status.

## Dependencies
Uses resource limits, signals, fork/wait, `/proc` parsing, and `utils.h`.

## Integration Points
Part of the mm stack expansion coverage and pairs with `stack_expansion_signal.c`, which tests signal-frame expansion.

## Risks
Stack layout, guard gaps, and rlimit behavior can vary by kernel configuration. Faulting at the wrong point can terminate the child before diagnostics are printed.

## Test/Build Signals
Pass means expected stack expansion/fault behavior occurred for the tested load/store patterns and all child cases returned expected statuses.
