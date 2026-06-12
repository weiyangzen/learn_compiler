# Research: sources/llvm-project/bolt/test/reorder-data-writable-ptload.c

## Purpose
This test verifies that BOLT's `--reorder-data` pass places a newly ordered hot `.data` section into a writable PT_LOAD segment.

## Important APIs and Data Structures
The relevant globals are `cold1`, `hot1`, `cold2`, and `cold3`; `_start()` mutates `hot1` and recurses to create a freestanding reference. The important binary sections are `.bolt.org.data` and `.data`.

## Control Flow
The test builds a PIE/fPIC freestanding binary, runs BOLT with `--reorder-data='.data'` and external fdata, and checks `llvm-readelf -SlW` for `.data` address/offset mapping to an RW LOAD segment.

## Dependencies
It depends on clang, BOLT data reordering, `llvm-readelf`, FileCheck, and the input fdata file in `Inputs`.

## Integration Points
It integrates BOLT data layout rewriting with ELF program-header permissions.

## Risks
The risk is producing hot data in a non-writable segment, which would create runtime faults. The test also guards against architecture-specific `.sdata` placement by using fPIC/PIE.

## Test/Build Signals
Signals are readelf output showing `.bolt.org.data` and an RW LOAD program header covering the reordered `.data` section.
