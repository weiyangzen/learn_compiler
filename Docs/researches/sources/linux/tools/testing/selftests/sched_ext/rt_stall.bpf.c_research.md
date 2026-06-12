# Research: sources/linux/tools/testing/selftests/sched_ext/rt_stall.bpf.c

## Purpose
Minimal sched_ext BPF scheduler used while testing that RT tasks cannot starve SCHED_EXT tasks.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, exit callback `rt_stall_exit`, and struct_ops `rt_stall_ops`.

## Control Flow
The BPF side has no scheduling policy callbacks; it records exit info when the scheduler is unregistered or errors.

## Dependencies
Depends on `scx/common.bpf.h` and UEI support.

## Integration Points
Paired with `rt_stall.c`, which attaches this scheduler during alternating FAIR/EXT runtime-share tests.

## Risks
Because policy is minimal, runtime behavior mainly depends on kernel sched_ext defaults and deadline server support.

## Test/Build Signals
Pass signal is clean UEI when userspace detaches after the RT stall workload.
