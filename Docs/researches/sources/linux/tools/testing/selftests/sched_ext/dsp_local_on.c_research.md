# Research: sources/linux/tools/testing/selftests/sched_ext/dsp_local_on.c

## Purpose
Harness for validating `SCX_DSQ_LOCAL_ON` dispatch from the companion BPF scheduler.

## Important APIs/Data Structures
Uses generated `dsp_local_on` skeleton, struct_ops attach/destroy, UEI checks, and `struct scx_test`.

## Control Flow
Setup opens, initializes compatibility, and loads the skeleton. Run attaches `dsp_local_on_ops`, sleeps one second, destroys the link, and expects UEI kind `SCX_EXIT_UNREG`. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, `scx/common.h`, and `scx_test.h`.

## Integration Points
Registered in the sched_ext runner as `dsp_local_on`.

## Risks
The test assumes one second is enough to exercise queueing and dispatch paths. Lack of scheduling activity could reduce coverage while still passing.

## Test/Build Signals
Pass is successful attach/detach and UEI unregister without error.
