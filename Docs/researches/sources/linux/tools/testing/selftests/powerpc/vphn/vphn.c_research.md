# Research: sources/linux/tools/testing/selftests/powerpc/vphn/vphn.c

## Purpose
PowerPC VPHN helper that unpacks mixed 16-bit and 32-bit associativity-domain fields returned by firmware, with a kernel-only wrapper around the H_HOME_NODE_ASSOCIATIVITY hypervisor call.

## Important APIs/Data Structures
Important C entry points/helpers: `vphn_unpack_associativity`, `hcall_vphn`. Includes: `asm/byteorder.h`, `asm/vphn.h`, `asm/hvcall.h`. Defines/constants: `VPHN_FIELD_UNUSED`, `VPHN_FIELD_MSB`, `VPHN_FIELD_MASK`. Kernel/libc calls visible in source: none visible in this file.

## Control Flow
This file provides helper routines or static implementation logic that callers include or link; control flow is driven by the consumer tests that call these functions.

## Dependencies
PowerPC VPHN and hypervisor ABI headers.

## Integration Points
Integrated into the PowerPC VPHN selftests and mirrors kernel topology/hypervisor associativity handling.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
