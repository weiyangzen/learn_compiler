# Research: sources/llvm-project/clang/test/Index/complete-and-plugins.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-and-plugins.c`
Purpose: verifies code completion still works when a Clang plugin is loaded via `-load` and `-add-plugin`. Dependency/integration: it requires `plugins, examples` and the `PrintFunctionNames` plugin, and the key risk is plugin side effects corrupting completion output or traversal order.
