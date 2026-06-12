# Research: sources/linux/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.c

## Purpose
User-space negative test for schedulers that set `SCX_OPS_ENQ_LAST` without defining `ops.enqueue()`.

## Important APIs/Data Structures
Uses generated `enq_last_no_enq_fails` skeleton, struct_ops attach, BSS `exit_kind`, and `struct scx_test` registration.

## Control Flow
Setup opens and loads the skeleton. Run attaches the scheduler, expects attach not to fail immediately but then verifies `exit_kind` became nonzero, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and sched_ext validation behavior.

## Integration Points
Registered as `enq_last_no_enq_fails` in the runner.

## Risks
If scheduler ejection is asynchronous, the immediate `exit_kind` check can be timing-sensitive.

## Test/Build Signals
Pass is nonzero BSS `exit_kind` after attach; staying loaded is failure.
