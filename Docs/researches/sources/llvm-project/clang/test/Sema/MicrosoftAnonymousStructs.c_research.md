# Research: sources/llvm-project/clang/test/Sema/MicrosoftAnonymousStructs.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftAnonymousStructs.c`
Purpose: matrix test for Microsoft anonymous struct/union support under `-fms-anonymous-structs`, `-fms-extensions`, and explicit disable flags. Important symbols are `nested2`, `nested3`, `test`, `nested4`, and member accesses in `foo`. Role: checks both extension warnings and actual member promotion behavior; risk is split expectations between enabled and disabled modes.
