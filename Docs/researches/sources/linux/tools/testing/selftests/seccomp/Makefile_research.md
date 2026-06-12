# Research: sources/linux/tools/testing/selftests/seccomp/Makefile

## Purpose
Builds seccomp selftest generated programs including the seccomp benchmark.

## Important APIs/Data Structures
Adds warning/linker flags and kernel header includes, links pthread through `LDFLAGS`, links libcap through `LDLIBS`, declares `TEST_GEN_PROGS := seccomp_bpf seccomp_benchmark`, and includes `../lib.mk`.

## Control Flow
The makefile relies on the generic kselftest framework to compile both generated programs and manage install/run targets.

## Dependencies
Depends on libcap, pthread, kernel headers, and `seccomp_bpf.c`/`seccomp_benchmark.c` sources.

## Integration Points
Connects `seccomp_benchmark.c` to the seccomp selftest collection alongside `seccomp_bpf`.

## Risks
Build environments missing libcap or kernel seccomp headers will fail. The benchmark is built as a test program even though its own comments note it reports performance rather than strict correctness only.

## Test/Build Signals
Build pass yields `seccomp_bpf` and `seccomp_benchmark`; runtime pass depends on each binary.
