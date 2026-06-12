# Research: sources/linux/tools/testing/selftests/rseq/rseq-riscv-bits.h

## Purpose
This header implements RISC-V templated rseq primitive bodies.

## Important APIs/Data Structures
It emits `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_offset_deref_addv`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV` enables membarrier offset-deref tests.

## Control Flow
Generated functions publish critical-section descriptors, compare CPU/MM-CID fields, perform operation-specific loads/stores/adds/copies, and commit through post-commit labels. Abort and failure labels signal retry or comparison failure to callers.

## Dependencies
The file depends on RISC-V operation macros from `rseq-riscv.h`, template macros, `rseq_get_abi()`, asm-goto support, and common compiler barriers.

## Integration Points
`rseq-riscv.h` includes this file under all template variants. `param_test.c` uses these primitives for spinlock, increment, list, buffer, memcpy, and membarrier modes.

## Risks
The offset-deref primitive is sensitive to pointer, offset, and register-width handling. Incorrect clobbers or missing memory barriers can create rare data-corruption failures under stress.

## Test/Build Signals
Build success validates RISC-V assembly. Runtime signals are passing rseq stress tests, especially with `-T r` membarrier mode for offset-deref coverage.
