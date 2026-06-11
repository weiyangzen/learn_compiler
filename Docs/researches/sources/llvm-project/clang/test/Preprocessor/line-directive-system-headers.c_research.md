# Research: sources/llvm-project/clang/test/Preprocessor/line-directive-system-headers.c

Source group: `group-006026-0ed4b7b61728`
Grouped report: `Docs/researches/groups/group-006026-0ed4b7b61728_research.md`

## `sources/llvm-project/clang/test/Preprocessor/line-directive-system-headers.c`
- Purpose: tests GNU line-marker diagnostics and include-stack/system-header effects, with and without `-Wsystem-headers`.
- Important configuration: dual `-verify` modes (`expected-*` and `system-*`) under `-pedantic`; cases exercise marker flags `1`, `2`, `3`, `4`, bad pop on empty stack, and system-header toggling via marker `3`.
- Integration role / risks / study notes: this is about diagnostic suppression policy, not just parsing validity; the main subtlety is that GNU markers can mutate “system header” state, while `#line` itself does not.
