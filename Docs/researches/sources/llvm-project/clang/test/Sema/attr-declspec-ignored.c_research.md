# Research: sources/llvm-project/clang/test/Sema/attr-declspec-ignored.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-declspec-ignored.c`
Purpose: checks that attributes placed before `struct/union/enum` keywords are ignored with a placement hint. Important symbols are forward declarations and block-scope declarations of `A/B/C`, plus definition-with-variable cases `D/E/F`. Integration role: protects diagnostics for misattached declaration-specifier attributes rather than silently misapplying them. Study note: both file-scope and block-scope forms are covered to keep warning text consistent.
