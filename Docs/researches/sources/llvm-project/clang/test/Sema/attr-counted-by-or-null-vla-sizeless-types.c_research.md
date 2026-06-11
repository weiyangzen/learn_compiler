# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-vla-sizeless-types.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-vla-sizeless-types.c`
Purpose: verifies `counted_by_or_null` cannot annotate flexible arrays whose element type is sizeless (`__SVInt8_t`). Integration role: complements pointer-focused sizeless tests with array/FAM-specific diagnostics. Study note: the error is intentionally two-part: the attribute kind is wrong for arrays and the element type itself is invalid.
