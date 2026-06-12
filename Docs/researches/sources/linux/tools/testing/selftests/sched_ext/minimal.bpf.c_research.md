# Research: sources/linux/tools/testing/selftests/sched_ext/minimal.bpf.c

## Purpose
Defines the absolute minimal sched_ext struct_ops scheduler used as a small load/attach fixture.

## Important APIs/Data Structures
Contains only license metadata and `struct sched_ext_ops minimal_ops` with a scheduler name.

## Control Flow
There are no policy callbacks; the kernel default behavior for missing optional callbacks is what is being exercised.

## Dependencies
Depends on `scx/common.bpf.h` and kernel acceptance of a minimal sched_ext operations object.

## Integration Points
Paired with `minimal.c` and reused by `total_bw.c` as a lightweight scheduler to attach while checking bandwidth accounting.

## Risks
Because it has no callbacks, it validates registration surface rather than scheduling policy. Kernel minimum-callback requirements would break this fixture.

## Test/Build Signals
Pass is successful skeleton load and struct_ops attach in companion tests.
