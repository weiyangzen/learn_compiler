# Research: sources/llvm-project/clang/include/clang/AST/ASTContextAllocate.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTContextAllocate.h`
- Purpose: declares the ASTContext placement `new` / `new[]` and matching `delete` overloads separately from the heavy `ASTContext.h`.
- Important symbols: `operator new(size_t, const clang::ASTContext&, size_t)`, array form, and the matching placement deletes.
- Dependencies: only forward declaration of `ASTContext` and `<cstddef>`.
- Integration role: lightweight include for files that need ASTContext-backed allocation syntax without including the full ASTContext definition.
- Risks: comments explicitly require these declarations to stay synchronized with definitions in `ASTContext.h`.
- Study notes: this is purely an allocation API shim; memory still belongs to `ASTContext` and must not be freed with normal `delete`.
