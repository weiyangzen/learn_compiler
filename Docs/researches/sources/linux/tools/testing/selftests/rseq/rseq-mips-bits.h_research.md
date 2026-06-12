# Research: sources/linux/tools/testing/selftests/rseq/rseq-mips-bits.h

## Purpose
This header implements the MIPS inline-assembly bodies for templated rseq primitives.

## Important APIs/Data Structures
It emits `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. These functions build `struct rseq_abi_cs` descriptors and use MIPS-specific rseq table, compare, abort, and memcpy macros.

## Control Flow
The primitive pattern is: publish rseq critical-section metadata, compare current CPU/MM-CID, perform operation-specific validation, commit via final store, or branch to abort/cmpfail/error labels. Retry behavior is handled by callers interpreting nonzero returns.

## Dependencies
The file depends on MIPS macros from `rseq-mips.h`, template macros, asm-goto support, `rseq_get_abi()`, and common compiler helpers.

## Integration Points
`rseq-mips.h` includes this file repeatedly to generate relaxed/release CPU-ID and MM-CID variants plus CPU-ID-independent helpers. `param_test.c` and `basic_percpu_ops_test.c` consume those variants indirectly through `rseq.h`.

## Risks
MIPS delay slots, register constraints, and endian-specific signature handling make the assembly fragile. This file does not advertise `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`, so the membarrier offset-deref test path is not implemented here.

## Test/Build Signals
Build success verifies syntax and template expansion. Runtime signals are passing per-CPU operation and buffer tests on MIPS.
