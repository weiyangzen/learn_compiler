# Research: sources/llvm-project/clang/test/Sema/attr-decl-after-definition-std.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-decl-after-definition-std.c`
Purpose: standard-attribute merging test after a definition, using C23/C++ spellings. `frob` accumulates `[[deprecated]]`, then `[[nodiscard]]`, then `[[maybe_unused]]`; `blob` shows GNU spelling still warns when attached after definition. Integration role: confirms late standard attributes can retroactively affect use diagnostics and AST state while nonstandard spellings remain restricted. Study note: the `FileCheck` AST dump asserts attribute accumulation on redeclaration chains.
