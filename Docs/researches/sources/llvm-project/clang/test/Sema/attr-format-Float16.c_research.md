# Research: sources/llvm-project/clang/test/Sema/attr-format-Float16.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-format-Float16.c`
Purpose: checks format-attribute diagnostics when `_Float16` bypasses default argument promotions. Important symbols are `a`, `b`, and `call_no_default_promotion`; one declaration is intentionally non-variadic to trigger GCC-compat warnings. Integration role: guards format checker type expectations on targets where `_Float16` is supported. Study note: `%f` still expects `double`, so `_Float16` is diagnosed even in a fixed-parameter function.
