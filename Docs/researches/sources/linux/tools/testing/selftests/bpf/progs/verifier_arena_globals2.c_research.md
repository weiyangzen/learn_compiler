# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_arena_globals2.c

## Purpose
This companion arena-globals test validates a second global layout/reservation scenario. It is focused on successful reservation of arena-backed global pages.

## Important APIs and Data Structures
The file defines an `arena` map and a syscall program `check_reserve2` annotated `__success __retval(0)`. It uses `bpf_arena_reserve_pages` to reserve pages associated with global arena data.

## Control Flow
`check_reserve2` computes the relevant arena address range, reserves pages, and returns zero when the reservation succeeds.

## Dependencies
It depends on `bpf_experimental.h`, `bpf_arena_common.h`, and arena kfunc support.

## Integration Points
The verifier runner or userspace selftest invokes the syscall program after object load to validate global arena relocation/reservation.

## Risks
Like the first globals test, behavior is sensitive to page-size macros and relocation records.

## Test/Build Signals
Successful verifier load and a zero return from `check_reserve2` are expected.
