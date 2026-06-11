# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/AlwaysInliner.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/AlwaysInliner.h`
Purpose: declares always-inline enforcement passes for new and legacy pass managers. Important symbols: `AlwaysInlinerPass`, `InsertLifetime` option, `run`, and `createAlwaysInlinerLegacyPass`. Dependencies: module pass manager and `Compiler.h`. Integration role: simple dedicated inliner for functions marked `always_inline`, often paired with later `GlobalDCE`. Risks/study notes: comment clarifies this does not handle call-site `always_inline` attributes and does not itself remove now-unused function definitions.
