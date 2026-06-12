# Research: sources/linux/tools/testing/selftests/arm64/abi/tpidr2.c

## Purpose
This freestanding nolibc kselftest verifies TPIDR2 register behavior across process start, read/write, sleep, fork, and raw clone with `CLONE_VM`.

## Important APIs/Data Structures
It directly reads/writes system register `S3_3_C13_C0_5`, uses `fork()`, raw `sys_clone()`, `waitpid()`, `msleep()`, and kselftest helpers. It defines five tests under `EXPECTED_TESTS`.

## Control Flow
`main()` checks `/proc/sys/abi/sme_default_vector_length` as a proxy for SME support. If present, it runs default-value, write/read, sleep preservation, fork inheritance/isolation, and clone zeroing/isolation tests. If not present, it reports all five tests skipped.

## Dependencies
The build uses nolibc and a static freestanding link rule. Runtime requires arm64 SME/TPIDR2 kernel support for non-skipped execution.

## Integration Points
Built by the ABI Makefile with a custom nolibc rule to avoid libc's TPIDR2 management. It is part of the arm64 ABI selftest suite.

## Risks
The raw clone path uses a manually allocated stack and low-level wait semantics. The test intentionally avoids libc abstractions, so syscall ABI and nolibc definitions must be correct.

## Test/Build Signals
It plans five tests. Skips indicate SME support is absent. Failures print TPIDR2 corruption, child inheritance, or clone behavior diagnostics.
