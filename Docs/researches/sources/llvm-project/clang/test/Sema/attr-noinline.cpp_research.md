# Research: sources/llvm-project/clang/test/Sema/attr-noinline.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-noinline.cpp`
Purpose: large C++ matrix for statement `[[clang::noinline]]`/`[[msvc::noinline]]`, precedence over function-level `always_inline`/`flatten`, ignored placements, and template-instantiation diagnostics. Important symbols include `always_inline_fn`, `flatten_fn`, `baz`, `variadic_baz`, `qux`, and `variadic_qux`; integration role is statement-attribute lowering and diagnostic suppression across templates, with notable risk in phase-1 vs instantiation-time duplicate diagnostics.
