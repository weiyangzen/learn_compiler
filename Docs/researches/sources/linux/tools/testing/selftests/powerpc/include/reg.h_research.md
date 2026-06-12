# Research: sources/linux/tools/testing/selftests/powerpc/include/reg.h

## Purpose
Central PowerPC register helper header for selftests, defining SPR access macros, register numbers, bit masks, and assembly load/store helpers.

## Important APIs/Data Structures
Defines `mfspr`, `mtspr`, memory barriers, many `SPRN_*` constants, PMU/EBB/TM/DEXCR/DSCR/AMR bits, VSX instruction emitters, and prototypes for GPR/FPR helper functions.

## Control Flow
Most content expands inline into assembly for reading/writing SPRs or emitting specific instructions; no standalone runtime function bodies are present here.

## Dependencies
Depends on PowerPC inline assembly support and consumers supplying the appropriate architecture build context.

## Integration Points
Included by DEXCR, DSCR, pkeys, and other low-level PowerPC tests as the shared register ABI vocabulary.

## Risks
SPR numbers and bit masks are hardware ABI details; wrong values can cause illegal instructions or misleading test results.

## Test/Build Signals
Compile-time success confirms inline assembly is accepted. Runtime consumers validate individual register operations.
