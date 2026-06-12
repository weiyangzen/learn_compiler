# Research: sources/linux/tools/testing/selftests/rseq/rseq-ppc-bits.h

## Purpose
This header implements PowerPC inline-assembly rseq primitive bodies.

## Important APIs/Data Structures
Generated primitives include `rseq_cmpeqv_storev`, `rseq_cmpnev_storeoffp_load`, `rseq_addv`, `rseq_cmpeqv_cmpeqv_storev`, `rseq_cmpeqv_trystorev_storev`, and `rseq_cmpeqv_trymemcpy_storev`. They rely on `struct rseq_abi_cs` descriptors and PPC operation macros for loads, stores, compare, memcpy, and abort handling.

## Control Flow
Each function stores its critical-section pointer, validates CPU/MM-CID, executes the operation-specific compare and mutation sequence, and commits with a final store. Abort and cmpfail sections return control to C labels, and impossible CPU mismatch paths call `rseq_bug()`.

## Dependencies
The file depends on `rseq-ppc.h`, template macros, asm-goto support, `rseq_get_abi()`, and compiler barrier helpers.

## Integration Points
Included repeatedly by `rseq-ppc.h`, it supplies the concrete primitive functions used by the rseq test suite.

## Risks
Hard-coded register usage must remain compatible with caller clobber declarations. There is no offset-deref add implementation advertised here, so the membarrier-specific rseq test mode is not available on PPC through this file.

## Test/Build Signals
Build success confirms assembler and template compatibility. Runtime signals are passing per-CPU operation tests and stress modes using PPC primitives.
