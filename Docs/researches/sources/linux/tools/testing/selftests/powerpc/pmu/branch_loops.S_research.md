# Research: sources/linux/tools/testing/selftests/powerpc/pmu/branch_loops.S

## Purpose
Provides a tight indirect-branch loop used by PMU tests to generate predictable branch events.

## Important APIs/Data Structures
Exports `indirect_branch_loop`, with `ITER_SHIFT` controlling loop iteration scaling.

## Control Flow
The function receives an iteration count, scales it, repeatedly loads a branch target into CTR, executes `bctr`, decrements, and returns when the loop is complete.

## Dependencies
Includes `<ppc-asm.h>` and uses PowerPC CTR/branch instructions.

## Integration Points
Linked into PMU tests that need deterministic branch activity for event counting or branch-history sampling.

## Risks
Compiler-independent assembly is predictable, but event counts can still vary by CPU implementation, speculation, and PMU configuration.

## Test/Build Signals
Build success and PMU branch-event tests observing expected count ranges validate this workload helper.
