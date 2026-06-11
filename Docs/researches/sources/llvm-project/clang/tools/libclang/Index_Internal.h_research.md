# Research: sources/llvm-project/clang/tools/libclang/Index_Internal.h

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/Index_Internal.h`
- Purpose: provides small internal compatibility helpers for libclang indexing and block-based visitor APIs.
- Important symbols/config: `INVOKE_BLOCK2` abstracts native blocks vs manual block structs; fallback defines `CXCursorAndRangeVisitorBlock`; `RangeComparisonResult` is shared by cursor visitation/ROI logic.
- Dependencies/integration/risk: supports Objective-C blocks and non-block compilers without changing external API. Main risk is platform/compiler-conditional behavior around blocks ABI.
