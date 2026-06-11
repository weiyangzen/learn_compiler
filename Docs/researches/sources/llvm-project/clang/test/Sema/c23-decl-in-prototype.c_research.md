# Research: sources/llvm-project/clang/test/Sema/c23-decl-in-prototype.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c23-decl-in-prototype.c`
Purpose: C23-specific rule change for declarations inside prototypes: only incomplete tag declarations should warn for invisibility, while complete inline definitions are tolerated if compatible. `f` warns on `struct Incomplete`, `g` is accepted with an inline complete definition, and the later `complicated`/`also_complicated` cases test nested tag compatibility by field name. Integration role: parser/type-merging coverage for new C23 prototype semantics. Study note: nested tag identity, not just outer struct name, is what drives the incompatibility diagnostic.
