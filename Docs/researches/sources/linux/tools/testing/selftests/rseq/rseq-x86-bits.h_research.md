# Research: sources/linux/tools/testing/selftests/rseq/rseq-x86-bits.h

## Purpose
This header implements x86 and x86_64 inline-assembly bodies for templated rseq primitives.

## Important APIs/Data Structures
It emits `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_offset_deref_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. The file contains separate 64-bit and 32-bit bodies and defines `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`.

## Control Flow
Generated functions use segment-relative TLS access through `rseq_offset`, publish critical-section descriptors, validate CPU/MM-CID, perform compare/add/load/store/copy operations, and commit. Abort and cmpfail sections return to C labels for retry or failure handling.

## Dependencies
The file depends on x86 macros from `rseq-x86.h`, template setup, asm-goto support, `rseq_offset`, compiler helper barriers, and correct ABI field offsets.

## Integration Points
Included repeatedly by `rseq-x86.h`, it supplies the primitive layer used by the entire rseq test suite on x86. The offset-deref primitive enables membarrier testing in `param_test.c`.

## Risks
There are two large architecture bodies in one file, increasing risk of drift between i386 and x86_64 behavior. Segment-relative operands, clobbers, and table labels must be exact for kernel restart semantics.

## Test/Build Signals
Build success validates the selected x86 body. Runtime signals include passing all rseq stress modes, especially `-T r` membarrier mode and release memory-order variants.
