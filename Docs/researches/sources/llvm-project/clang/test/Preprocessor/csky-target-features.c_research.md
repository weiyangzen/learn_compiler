# Research: sources/llvm-project/clang/test/Preprocessor/csky-target-features.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/csky-target-features.c`
Purpose: validates CSKY target predefines. Important symbols/configuration: uppercase/lowercase forms of `__CK810__`, `__CKCORE__`, `__CSKYABI__`, endianness macros `__CSKYLE__`, `__cskyLE__`. Dependencies: CSKY target info macro emission. Integration role: freezes compiler-provided ABI/ISA macros for CSKY builds. Risks: low but architecture support is niche, so regressions may otherwise go unnoticed. Study notes: explicitly checks both legacy uppercase and lowercase spellings.
