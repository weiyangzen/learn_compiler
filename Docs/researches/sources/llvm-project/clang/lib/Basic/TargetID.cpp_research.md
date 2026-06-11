# Research: sources/llvm-project/clang/lib/Basic/TargetID.cpp

Source group: `group-004852-1ea2a62bb738`
Grouped report: `Docs/researches/groups/group-004852-1ea2a62bb738_research.md`

## `sources/llvm-project/clang/lib/Basic/TargetID.cpp`
- Purpose: parses, validates, canonicalizes, compares, and filename-sanitizes target IDs, currently with concrete support for AMDGPU feature-bearing IDs.
- Important symbols: `getAllPossibleTargetIDFeatures`, `getProcessorFromTargetID`, `parseTargetIDWithFormatCheckingOnly`, `parseTargetID`, `getCanonicalTargetID`, `getConflictTargetIDCombination`, `isCompatibleTargetID`, `sanitizeTargetIDInFileName`.
- Dependencies: LLVM triples, AMDGPU target parser, `StringMap`, `SmallSet`, `SmallVector`, `sys::path`.
- Integration role: supports offloading / multi-target workflows where target IDs encode processor plus per-target feature toggles such as `sramecc` and `xnack`.
- Risks: `getConflictTargetIDCombination` and `isCompatibleTargetID` dereference the result of `parseTargetIDWithFormatCheckingOnly` without checking for `nullopt`, so they assume prevalidated input; feature handling is target-specific and currently sparse outside AMDGPU.
- Study notes: canonicalization sorts features alphabetically and canonicalizes processor names first; unspecified feature values are treated as incompatible in `isCompatibleTargetID`, despite the comment describing an “All” default.
