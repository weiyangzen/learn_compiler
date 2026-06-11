# Research: sources/llvm-project/clang/test/Index/single-file-parse-undefined-function-like-macro.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/single-file-parse-undefined-function-like-macro.c`
Purpose: verify `-single-file-parse` handles a defined function-like macro in conditional compilation without spurious “not defined” diagnostics. The split payload defines `FUNCTION_LIKE_MACRO()`, then `#if FUNCTION_LIKE_MACRO()` selects `then_fn`; `CHECK`/`CHECK-NOT` ensure the correct branch is indexed and no undefined-macro error appears. Study note: this targets preprocessing state preservation in single-file mode.
