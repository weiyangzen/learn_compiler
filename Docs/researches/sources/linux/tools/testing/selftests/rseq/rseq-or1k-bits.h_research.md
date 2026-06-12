# Research: sources/linux/tools/testing/selftests/rseq/rseq-or1k-bits.h

## Purpose
This header implements OR1K templated rseq primitives with inline asm-goto.

## Important APIs/Data Structures
It emits `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_offset_deref_addv`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. It defines `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`, enabling the membarrier test path.

## Control Flow
Each primitive starts by registering the active critical section, validates CPU/MM-CID, performs its compare/add/load/store/copy operation, and commits at a post-commit label. Abort and comparison-failure labels return retry/failure signals to callers.

## Dependencies
The file depends on OR1K operation macros from `rseq-or1k.h`, template setup, `rseq_get_abi()`, `rseq_after_asm_goto()`, and asm-goto support.

## Integration Points
It is included by `rseq-or1k.h` under multiple template configurations. `param_test.c` can use the offset-deref add primitive for `MEMBARRIER_CMD_PRIVATE_EXPEDITED_RSEQ` coverage.

## Risks
The offset-deref primitive is especially sensitive because it dereferences a changing pointer plus CPU-scaled offset inside an rseq critical section. Register clobbers and label strings must remain synchronized with the OR1K macro layer.

## Test/Build Signals
Build success indicates template expansion and assembler syntax are valid. Runtime success is visible in spinlock/list/buffer/memcpy tests and membarrier mode when available.
