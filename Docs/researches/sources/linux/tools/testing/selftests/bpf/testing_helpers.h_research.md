# Research: sources/linux/tools/testing/selftests/bpf/testing_helpers.h

## Purpose
`testing_helpers.h` declares the common helper API implemented in `testing_helpers.c` for BPF user-space selftests.

## Important APIs/data structures
The header declares filter parsing, BPF object/raw-program loading, link info lookup, perf sample-rate reading, module lifecycle helpers, `kern_sync_rcu()`, translated instruction retrieval, `testing_prog_flags()`, and `is_jit_enabled()`. It also provides stringification macros `TO_STR()` and inline `get_time_ns()`.

## Control flow
Only `get_time_ns()` executes locally, reading `CLOCK_MONOTONIC` and returning nanoseconds. All other behavior is implemented in the `.c` file.

## Dependencies
It includes `<stdbool.h>`, libbpf/BPF headers, and `<time.h>`. It forward-declares `struct test_filter_set` and `struct bpf_insn` to avoid forcing all consumers to include the full runner or kernel instruction definitions.

## Integration points
Consumers across the selftest tree include this header when they need consistent program load flags, module lifecycle, test filtering, or translated instruction inspection. `test_progs.h` also includes it, making many declarations broadly available to prog tests.

## Risks
Function declarations expose low-level ownership expectations, especially `get_xlated_program()` allocating `*buf` for caller cleanup. Module helper declarations wrap privileged syscalls and can be misused outside kselftest contexts. The inline timer assumes `clock_gettime()` succeeds.

## Test/build signals
Compilation of helper users validates signatures. Runtime validation is indirect through callers such as `test_progs`, `test_verifier`, and `test_tag`.
