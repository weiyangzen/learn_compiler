# Research: sources/linux/include/linux/soc/marvell/octeontx2/asm.h

## Purpose
Provides OcteonTX2/CN10K low-level ARM64 assembly helpers for LMT store flushing and atomic addition, with harmless stubs on non-ARM64 builds.

## Important APIs/Data Structures
`otx2_lmt_flush(ioaddr)` emits an LSE `ldeor` operation for LMTST paths. `cn10k_lmt_flush(val, addr)` emits `steorl` with release semantics. `otx2_atomic64_fetch_add()` wraps `ldadda`. Non-ARM64 builds define stubs.

## Control Flow
Callers prepare LMT store data and invoke a flush helper to commit it to a coprocessor address. The atomic helper updates shared 64-bit counters using LSE semantics.

## Dependencies
Real behavior requires ARM64, LSE instruction support, and Marvell OcteonTX2/CN10K hardware. The header also depends on inline assembly constraints and integer types.

## Integration Points
CPT crypto enqueue and NIX packet send paths use these helpers for hardware submission.

## Risks
Memory ordering and assembly constraints are critical; misuse can lose submissions. Non-ARM64 stubs are only compile aids and not functional hardware behavior.

## Test/Build Signals
Build signals include ARM64 and non-ARM64 compilation. Runtime signals include successful CPT/NIX enqueue operations and expected atomic counter behavior under concurrency.
