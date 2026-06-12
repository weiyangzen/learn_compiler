# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/build_id.c

## Purpose
Tests build-ID collection from stack traces in nofault and sleepable BPF contexts using uprobes.

## Important APIs/data structures
Uses `test_build_id.skel.h`, `struct bpf_stack_build_id`, `BPF_BUILD_ID_SIZE`, build ID statuses, `read_build_id`, `bpf_program__attach`, skeleton BSS arrays, and helper-triggering commands against `./uprobe_multi`.

## Control flow
`serial_test_build_id()` reads the expected build ID from `uprobe_multi`, then runs nofault paged-out, nofault paged-in, and sleepable subtests. Each attaches the relevant uprobe, triggers the user binary, checks collected stack size, optionally prints stack frames, and verifies status/build ID behavior.

## Dependencies
Depends on `uprobe_multi` test binary, generated skeleton, uprobes, and build ID availability in the executable.

## Integration points
Connects BPF stack build ID helpers to user-space uprobes and validates fallback behavior when build ID memory is not resident.

## Risks
Paging behavior is environment-sensitive. Nofault mode intentionally returns IP when build ID data is paged out, while sleepable mode should fault it in.

## Test/build signals
Pass signals are a full-size parsed build ID, positive BSS result byte count, valid build ID for resident/sleepable cases, IP status for nofault paged-out, and byte-for-byte build ID match.
