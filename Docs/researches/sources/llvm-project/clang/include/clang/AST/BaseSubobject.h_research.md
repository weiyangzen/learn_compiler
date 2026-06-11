# Research: sources/llvm-project/clang/include/clang/AST/BaseSubobject.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/BaseSubobject.h`
Purpose: compact value type identifying a specific direct or indirect base subobject by `(CXXRecordDecl*, CharUnits offset)`. It also defines `DenseMapInfo<BaseSubobject>` so the pair can be used efficiently as a key. Integration role: comments point directly to vtable/VTT generation and other layout-sensitive inheritance algorithms. Risks/study notes: equality and hashing are pure identity+offset; any semantic changes in how offsets are represented must stay consistent with `CharUnits` hashing and with canonical record identity.
