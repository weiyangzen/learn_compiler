# Research: sources/linux/tools/testing/selftests/rseq/rseq-or1k.h

## Purpose
This OpenRISC header defines rseq signature, memory barriers, assembly operations, and template expansion for OR1K rseq primitives.

## Important APIs/Data Structures
It defines `RSEQ_SIG` as an `l.nop` signature, `l.msync` barriers, acquire/release helpers, rseq table and abort macros, compare/store/load helpers, memcpy support, and `RSEQ_ASM_OP_R_DEREF_ADDV` for offset-deref add operations.

## Control Flow
The header emits template variants by including `rseq-or1k-bits.h` under CPU-ID, MM-CID, and CPU-ID-independent modes. Runtime control is in the generated inline assembly.

## Dependencies
It depends on OpenRISC assembler syntax, rseq common helper macros, and `rseq-or1k-bits.h`.

## Integration Points
Selected by `rseq.h` on OR1K, it supports both the common per-CPU tests and the offset-deref membarrier test path because the bits header declares `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`.

## Risks
OpenRISC branch delay and register conventions are embedded in the macros. Incorrect `RSEQ_SIG` or table metadata would prevent kernel restart handling from recognizing abort sequences.

## Test/Build Signals
OR1K build success validates assembler compatibility. Runtime signals include per-CPU primitive tests and, where enabled, membarrier offset-deref stress coverage.
