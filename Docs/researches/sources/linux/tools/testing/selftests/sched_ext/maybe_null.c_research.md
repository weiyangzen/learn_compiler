# Research: sources/linux/tools/testing/selftests/sched_ext/maybe_null.c

## Purpose
User-space verifier test for sched_ext nullable task-pointer handling.

## Important APIs/Data Structures
Includes skeletons for the success scheduler and two failure schedulers, then registers one `maybe_null` runner test.

## Control Flow
Run attempts to open/load the success skeleton and expects success, then attempts the dispatch-failure and yield-failure skeletons and expects their loads to fail. It destroys any opened skeletons before returning.

## Dependencies
Depends on libbpf skeletons generated from `maybe_null.bpf.c`, `maybe_null_fail_dsp.bpf.c`, and `maybe_null_fail_yld.bpf.c`.

## Integration Points
Registered as `maybe_null` in the sched_ext runner.

## Risks
Expected verifier rejection messages are not checked, only load failure; unrelated verifier failures could satisfy the negative path.

## Test/Build Signals
Pass is success variant loads and both unsafe variants fail to load.
