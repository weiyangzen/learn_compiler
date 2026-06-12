# Research: sources/linux/tools/testing/selftests/powerpc/vphn/test-vphn.c

## Purpose
Table-driven userspace selftest for PowerPC VPHN associativity decoding. It includes the decoder implementation directly and verifies packed hypervisor register images against expected big-endian associativity arrays.

## Important APIs/Data Structures
Important C entry points/helpers: `test_one`, `test_vphn`, `main`. Includes: `stdio.h`, `byteswap.h`, `utils.h`, `subunit.h`, `vphn.c`. Defines/constants: `cpu_to_be32`, `be32_to_cpu`, `be16_to_cpup`, `cpu_to_be64`, `cpu_to_be32`, `be32_to_cpu`, `be16_to_cpup`, `cpu_to_be64`. Kernel/libc calls visible in source: none visible in this file.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
standard libc/POSIX shell or compiler environment plus the local selftests tree.

## Integration Points
Integrated into the PowerPC VPHN selftests and mirrors kernel topology/hypervisor associativity handling.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
