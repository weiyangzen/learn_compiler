# Research: sources/llvm-project/clang/include/clang/AST/NonTrivialTypeVisitor.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/NonTrivialTypeVisitor.h`
- Purpose: header-only CRTP visitors for branching on non-trivial destruction/default-initialization/copy semantics of `QualType`.
- Important symbols: `DestructedTypeVisitor`, `DefaultInitializedTypeVisitor`, and `CopiedTypeVisitor<IsMove>` dispatch on `QualType`’s destruction / primitive default-init / primitive copy enums to derived hooks like `visitARCStrong`, `visitStruct`, `visitPtrAuth`, `visitVolatileTrivial`, etc.
- Dependencies/configuration: depends only on `Type.h` and `QualType`’s semantic classification APIs.
- Integration role: gives codegen/semantic lowering a reusable way to implement operations over ARC, non-trivial C structs, C++ destructors, pointer-auth copies, and trivial cases without repeating switch logic.
- Risks: derived visitors must implement the right hook surface; missing hooks become compile errors or semantic omissions. `CopiedTypeVisitor` also calls `preVisit` before dispatch, so derived classes must know that extra extension point exists.
- Study notes: these are classification visitors, not AST visitors. They encode Clang’s internal taxonomy of “non-trivial for primitive operation X”.
