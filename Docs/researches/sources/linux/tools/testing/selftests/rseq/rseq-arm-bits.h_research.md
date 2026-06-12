# Research: sources/linux/tools/testing/selftests/rseq/rseq-arm-bits.h

## Purpose
This header implements ARM inline-assembly bodies for templated rseq primitives.

## Important APIs/Data Structures
Generated primitives include `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`, each suffixed by the active template. They use `struct rseq_abi_cs`, rseq table definitions, CPU/MM-CID comparison fields, and asm-goto failure labels.

## Control Flow
Each primitive publishes the active critical-section descriptor, compares the expected CPU/MM-CID, performs operation-specific comparisons or copies, commits with a final store, and jumps to abort or comparison-failure labels on restart or mismatch. Return values distinguish success, comparison failure, and fatal internal mismatch.

## Dependencies
The file depends on macros from `rseq-arm.h`, template setup from `rseq-bits-template.h`, compiler asm-goto support, and ABI access through `rseq_get_abi()`.

## Integration Points
It is included multiple times by `rseq-arm.h` to emit all required variants. Higher-level tests call these primitives through wrappers in `rseq.h`.

## Risks
Inline assembly register constraints, label numbering, and abort table entries must stay synchronized. The file has no `rseq_offset_deref_addv` support, so membarrier offset-deref testing is unavailable on ARM through this implementation.

## Test/Build Signals
Compile success on ARM validates assembler syntax. Runtime coverage comes from per-CPU spinlock/list/buffer/memcpy tests and any compare-twice or memory-order variants built from `param_test.c`.
