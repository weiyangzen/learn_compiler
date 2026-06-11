# Research: sources/llvm-project/clang/test/Index/pch-warn-as-error-code-split.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/pch-warn-as-error-code-split.cpp`
Purpose: ensure warnings in the current source still behave correctly when an included header had a warning promoted to error during PCH/indexing-related flows. The visible body tests uninitialized-variable diagnostics after including a header with an unused local.

Important symbols/configuration: `env CINDEXTEST_EDITING=1`, flags `-Wuninitialized -Werror=unused`, include of `pch-warn-as-error-code-split.h`, local `x1/x2`, and `foo_head()`. Dependencies are libclang editing mode, diagnostic preservation across preamble/header processing, and standard warning groups. Risk is diagnostic-order brittleness.

Study notes: the key assertion is that `unused variable 'x'` is still an error from the header, but `x1` remains a warning rather than cascading into undeclared-identifier fallout.
