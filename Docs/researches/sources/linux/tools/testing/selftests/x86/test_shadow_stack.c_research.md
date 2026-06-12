# Research: sources/linux/tools/testing/selftests/x86/test_shadow_stack.c

## Purpose
Comprehensively tests x86 shadow stack user ABI, including creation, pivoting, access faults, GUP, mprotect, userfaultfd, guard gaps, compat signal behavior, uprobes, and ptrace interactions.

## Important APIs/Data Structures
Defines shadow-stack constants for `map_shadow_stack` and `ARCH_SHSTK_*`, helpers `get_ssp()`, `create_shstk()`, `reset_shstk()`, `try_shstk()`, handlers, and test cases `test_shstk_pivot()`, `test_shstk_faults()`, `test_shstk_violation()`, `test_gup()`, `test_mprotect()`, `test_userfaultfd()`, `test_guard_gap_*()`, `test_32bit()`, `test_uretprobe()`, and `test_ptrace()`.

## Control Flow
`main()` enables/probes shadow stack support, then runs targeted subtests. Each subtest allocates shadow or normal memory, performs an operation that should succeed or fault, recovers through signal handlers or child processes, and records pass/fail for the ABI behavior under test.

## Dependencies
Uses raw syscalls, `arch_prctl`, `mmap`, `mprotect`, `userfaultfd`, pipes, ptrace, perf uprobes, signals, `/sys` perf metadata, and x86 CET instructions such as reading/writing SSP.

## Integration Points
Validates the kernel's userspace CET shadow stack implementation across memory management, signal, tracing, and compat boundaries.

## Risks
Many subtests depend on CPU CET support, kernel config, permissions for perf/userfaultfd/ptrace, 32-bit compat availability, and exact signal fault codes; robust skip handling is important.

## Test/Build Signals
A passing run prints successful subtest outcomes after enabling shadow stack; unsupported features should skip rather than fail, while unexpected faults or writable shadow-stack accesses fail.
