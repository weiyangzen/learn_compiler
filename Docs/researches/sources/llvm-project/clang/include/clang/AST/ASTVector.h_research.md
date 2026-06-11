# Research: sources/llvm-project/clang/include/clang/AST/ASTVector.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTVector.h`
Purpose: bump-allocator-style vector whose storage comes from `ASTContext`, with manual growth and destruction logic. Important details are move-only ownership, arena allocation in `grow`, tag-bit reuse through `PointerIntPair`, and class/POD split behavior (`uninitialized_copy` vs `memcpy`). Integration role: this is a low-level container used by AST nodes that need appendable storage without normal heap ownership. Risks/study notes: memory is never freed because `ASTContext` is an arena, copying is intentionally absent, and the tag-bit escape hatch is explicitly described as a hack, so subclasses/users rely on non-obvious container internals.
