# Research: sources/llvm-project/lld/ELF/AArch64ErrataFix.h

## Purpose
This header declares the AArch64 Cortex-A53 erratum 843419 patcher interface used by the ELF linker. It exposes a small public class that can scan executable sections and insert synthetic patch sections when vulnerable instruction sequences are found.

## Important APIs and Data Structures
- `AArch64Err843419Patcher` owns the erratum-fix pass for one `Ctx`.
- The constructor stores `Ctx &ctx`.
- `bool createFixes()` is the only public operation and returns true when patch sections were added to output sections.
- `patchInputSectionDescription()` scans one `InputSectionDescription` and returns `Patch843419Section *` objects requiring insertion.
- `insertPatches()` merges generated patches into an input-section description.
- `init()` populates the mapping-symbol cache.
- `sectionMap` maps `InputSection *` to a pair of section symbol and ordered mapping symbols. The map is used to distinguish code from inline data in executable sections.
- `initialized` prevents rebuilding the cache across repeated address-dependent patch passes.

## Control Flow
The header defines the intended lifecycle: construct the patcher with a link context, call `createFixes()`, and let the implementation lazily call `init()` before scanning. Internally, per-section scans produce patch objects, and insertion updates the section description. Because the erratum pass may be run repeatedly after address changes, the mapping-symbol cache persists once initialized.

## Dependencies
The header forward-declares lld ELF classes used by the implementation: `Ctx`, `Defined`, `InputSection`, `InputSectionDescription`, and `Patch843419Section`. It includes LLVM containers (`DenseMap`, `SmallVector`) and standard `vector`.

## Integration Points
- Implemented by `AArch64ErrataFix.cpp`.
- Consumed by the AArch64 ELF link flow that enables the Cortex-A53 843419 fix.
- The private `sectionMap` contract mirrors AArch64 ABI mapping-symbol behavior, so it must stay consistent with the source file's `$x`/`$d` handling.

## Risks
- The public API only returns a boolean, so callers must already understand that true means output addresses need recomputation and the pass may need to run again.
- The forward declaration of `Patch843419Section` keeps the header light but means consumers cannot inspect patch sections directly.
- The cache assumes input mapping symbols do not change between patch passes.

## Test/Build Signals
- Header build validation comes from compiling `AArch64ErrataFix.cpp` and any link pipeline file that constructs `AArch64Err843419Patcher`.
- Behavioral tests should verify that repeated `createFixes()` calls reuse initialized mapping data and only report true when patches are inserted.
