# Research: sources/linux/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.bpf.c

## Purpose
Defines an intentionally invalid scheduler configuration: `SCX_OPS_ENQ_LAST` is set without an enqueue callback, so the kernel should eject it.

## Important APIs/Data Structures
Contains BSS `exit_kind`, sleepable exit callback `enq_last_no_enq_fails_exit`, and struct_ops `enq_last_no_enq_fails_ops` with the problematic flag.

## Control Flow
On scheduler exit, the exit callback stores `info->kind`. There is no runqueue behavior because the test is about attach-time/runtime validation of flags versus callbacks.

## Dependencies
Depends on sched_ext struct_ops validation and `scx/common.bpf.h`.

## Integration Points
Paired with `enq_last_no_enq_fails.c`, which asserts the scheduler did not remain loaded.

## Risks
This negative test depends on kernel validation semantics for `SCX_OPS_ENQ_LAST`; if semantics change, expected behavior changes.

## Test/Build Signals
Runtime pass is userspace observing a nonzero exit kind after attach.
