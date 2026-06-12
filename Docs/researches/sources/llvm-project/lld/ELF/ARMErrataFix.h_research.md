# Research: sources/llvm-project/lld/ELF/ARMErrataFix.h

## Purpose
This header declares the ARM Cortex-A8 erratum 657417 patcher interface for lld's ELF linker. The patcher scans Thumb code ranges and inserts synthetic branch patches when vulnerable branch-boundary patterns are found.

## Important APIs and Data Structures
- `ARMErr657417Patcher` owns the fix pass for a single `Ctx`.
- `bool createFixes()` is the public entry point and reports whether patches were added to output sections.
- `patchInputSectionDescription()` scans one input-section description and returns patch sections.
- `insertPatches()` merges generated patches into the section list.
- `init()` builds the mapping-symbol cache.
- `sectionMap` maps `InputSection *` to sorted mapping symbols. It is used by the implementation to identify Thumb ranges among mixed ARM, Thumb, and data content.
- `initialized` guards the cache across repeated address-dependent passes.

## Control Flow
The class is constructed with `Ctx &`. Callers invoke `createFixes()` after addresses are assigned. The implementation initializes mapping symbols once, scans eligible executable sections, creates `Patch657417Section` objects, inserts them, and returns true if section layout changed.

## Dependencies
The header forward-declares `Ctx`, `Defined`, `InputSection`, `InputSectionDescription`, and `Patch657417Section`. It includes lld common definitions, LLVM `DenseMap`, and standard `vector`.

## Integration Points
- Implemented by `ARMErrataFix.cpp`.
- Used by the ARM target link flow when `--fix-cortex-a8`-style erratum mitigation is active.
- The cached mapping-symbol contract must remain compatible with ARM mapping symbols `$a`, `$t`, and `$d`.

## Risks
- Callers only receive a boolean, so the surrounding link pipeline must know to rerun address assignment and possibly invoke the pass again.
- The cache assumes the set of input mapping symbols is stable after initialization.
- This header hides patch-section details, which keeps coupling low but makes external validation depend on implementation behavior.

## Test/Build Signals
- Header build validation comes from compiling the erratum implementation and its callers.
- Behavioral tests should confirm that `createFixes()` reports true only when patches are inserted and that repeated calls can converge without rebuilding mapping-symbol state.
