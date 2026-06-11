# Research: sources/llvm-project/clang/test/Index/pch-warn-as-error-code-split.h

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/pch-warn-as-error-code-split.h`
Purpose: header-side trigger for the warning-as-error scenario used by the paired `.cpp` test. It deliberately defines a static function with an unused local.

Important symbols/configuration: `static void foo_head() { int x; }`. Dependencies are only the consumer test and warning flags supplied externally. Risk is intentionally simple: any header edit that uses `x` would invalidate the paired diagnostic test.

Study notes: this file exists purely as diagnostic stimulus, not as an independent behavior check.
