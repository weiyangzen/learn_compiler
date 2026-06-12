# Research: sources/linux/tools/testing/selftests/rseq/rseq-s390-bits.h

## Purpose
This header implements s390 inline-assembly bodies for templated rseq primitives.

## Important APIs/Data Structures
Generated primitives include `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. They use `struct rseq_abi_cs`, s390 table/abort macros, and CPU/MM-CID field comparisons.

## Control Flow
Each primitive sets the active critical section, validates CPU/MM-CID, performs compare/load/store/copy work, and commits. Abort and comparison-failure paths branch into C labels after `rseq_after_asm_goto()` barriers.

## Dependencies
The file depends on `rseq-s390.h`, template macros, asm-goto support, `rseq_get_abi()`, and compiler helper macros.

## Integration Points
Included repeatedly by `rseq-s390.h`, it supplies concrete primitive variants for the rseq tests.

## Risks
s390 branch and section syntax must match the surrounding macro definitions. Lack of offset-deref add support limits membarrier test coverage for this architecture.

## Test/Build Signals
Build success checks assembler compatibility. Runtime success is passing spinlock, increment, list, buffer, and memcpy rseq tests on s390.
