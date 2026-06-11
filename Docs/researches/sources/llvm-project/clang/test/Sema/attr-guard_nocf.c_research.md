# Research: sources/llvm-project/clang/test/Sema/attr-guard_nocf.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-guard_nocf.c`
Purpose: validates Windows `guard(nocf)` acceptance and misuse diagnostics across MSVC-style and GNU-style spellings, plus non-Windows ignore behavior. Important cases include function definitions, wrong subjects (variables/params/typedefed function pointers), missing/invalid arguments, duplicate arguments, and unsupported identifier `cf`. Integration role: protects Control Flow Guard opt-out parsing for both MS ABI and MinGW frontends. Study note: the non-Windows half expects plain “unknown attribute” for GNU spelling.
