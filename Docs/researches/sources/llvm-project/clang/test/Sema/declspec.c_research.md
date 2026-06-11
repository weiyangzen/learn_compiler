# Research: sources/llvm-project/clang/test/Sema/declspec.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/declspec.c`
Mixed parsing/Sema test for declaration specifiers, malformed structs, function-type qualifiers, and duplicate specifiers. Important symbols include `T`, `foo`, `validTypeDecl`, `f/fptr`, and `pr8264_*`; the file depends on Clang’s declarator parsing, qualifier rules, and duplicate-specifier diagnostics. Integration role is broad parser regression coverage; risk is that parse recovery around missing `;` can cascade.
