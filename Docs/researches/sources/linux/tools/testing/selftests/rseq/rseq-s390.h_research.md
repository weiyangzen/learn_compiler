# Research: sources/linux/tools/testing/selftests/rseq/rseq-s390.h

## Purpose
This s390 header defines rseq signature, barrier helpers, table/abort macros, and template expansion for s390 rseq primitives.

## Important APIs/Data Structures
It defines `RSEQ_SIG` using `trap4`, `bcr 15,0` barriers, acquire/release helpers, long-word instruction mnemonics, rseq table metadata, CPU/MM-CID comparisons, abort sections, and comparison-failure sections.

## Control Flow
The header generates CPU-ID, MM-CID, and CPU-ID-independent variants by including `rseq-s390-bits.h` under template macros. Runtime behavior lives in the generated asm-goto sections and failure sections.

## Dependencies
It depends on s390 assembler syntax, common rseq macros, and `rseq-s390-bits.h`.

## Integration Points
Selected by `rseq.h` on s390, it provides primitives used by the rseq selftests. The failure sections integrate with kernel rseq abort handling through the emitted tables and signature.

## Risks
The trap signature and failure-section layout are ABI-sensitive. This architecture file does not expose offset-deref add support, so membarrier offset-deref tests are skipped.

## Test/Build Signals
s390 build success validates macro expansion. Runtime success is observed through the common rseq primitive tests.
