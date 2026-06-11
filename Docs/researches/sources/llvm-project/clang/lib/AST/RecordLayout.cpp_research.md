# Research: sources/llvm-project/clang/lib/AST/RecordLayout.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/RecordLayout.cpp`
- Purpose: stores computed record layout metadata and manages its lifetime.
- Important symbols: `ASTRecordLayout::Destroy`, the C-layout constructor, and the C++-layout constructor that allocates/populates `CXXRecordLayoutInfo`.
- Stored state: size/data size, required/preferred/unadjusted alignment, field offsets, and for C++ records also primary-base info, non-virtual layout, base/vbase offset maps, vfptr/vbptr flags, zero-sized-object markers, and largest empty-subobject size.
- Integration role: this is a compact container used after layout computation; other AST and CodeGen code consume these offsets/alignment facts rather than recomputing layout.
- Risks: lifetime is manual and tied to `ASTContext` allocation/deallocation; invariants are mostly unchecked outside `assert`s; callers must distinguish `Size` from `DataSize` and virtual vs non-virtual layout fields correctly.
- Study notes: the debug-only checks enforce ABI assumptions that a primary base sits at offset zero, with separate logic for virtual-primary-base ABIs.
