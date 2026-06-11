# Research: sources/llvm-project/clang/include/clang/AST/RecordLayout.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/RecordLayout.h`
Core AST-side representation of computed struct/class/union layout, managed by `ASTContext`. `ASTRecordLayout` stores size/alignment/data size, per-field bit offsets, and optional C++-specific layout info: non-virtual size/alignment, primary base, base/vbase offset maps, VFPtr/VBPtr state, zero-sized-object flags, and Microsoft ABI vtordisp/vbptr details. Integration role is high-value ABI machinery used after record layout computation. Risks are correctness-critical: many accessors assert C++-layout presence, offsets are split across bits/chars, and ABI-specific flags must stay coherent.
