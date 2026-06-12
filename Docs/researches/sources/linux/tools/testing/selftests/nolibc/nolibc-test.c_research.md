# Research: sources/linux/tools/testing/selftests/nolibc/nolibc-test.c

## Purpose
Implements the main nolibc regression and conformance test program. It can be built against nolibc or a host libc and exercises startup state, errno, constructors, syscalls, stdio, strings, memory, process control, timers, filesystem operations, and many libc wrappers.

## Important APIs/Data Structures
Core structures and helpers include `struct test`, `enum RESULT`, `result()`, `errorname()`, the `EXPECT_*` assertion macros, and many `expect_*()` functions for integer, pointer, string, syscall, and errno comparisons. Global startup probes track `test_argc`, `test_argv`, `test_envp`, `argv0`, constructor state, endianness, and whether the binary is nolibc or glibc.

## Control Flow
The program initializes constructor bits, captures process startup state, then runs numbered test groups using line-number-based `CASE_TEST()` entries. Each case prints a result marker and increments a failure count. The startup group validates argv/environ/auxv layout, constructor execution, `program_invocation_name`, and linkage helpers; later groups exercise kernel and libc-facing behavior through the same expectation macros.

## Dependencies
Depends on a broad libc/nolibc header surface, Linux syscalls and procfs for some tests, `nolibc-test-linkage.h`, compiler constructor support, and the build mode selected by `Makefile.nolibc`.

## Integration Points
This is the executable installed as `/init` for QEMU system tests and run directly for local or user-mode tests. `Makefile.nolibc` parses its `[OK]`, `[FAIL]`, `[SKIPPED]`, and total-error output.

## Risks
The source intentionally mixes nolibc and host-libc compatibility paths, so disabled or stubbed tests under non-nolibc builds can hide coverage gaps. Some checks depend on `/proc`, `/tmp`, namespace support, timers, and architecture-specific ABI details.

## Test/Build Signals
A good run prints per-case markers and a final total-error line consumed by the makefile `REPORT` awk script. Build failures often indicate missing nolibc API coverage or ABI-specific compile issues.
