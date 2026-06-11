# Research: sources/llvm-project/clang/test/Analysis/deprecated-flags-and-options.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/deprecated-flags-and-options.cpp`
CLI-compatibility test for removed analyzer flags/configs. It expects hard errors for `-analyzer-store=region`, `-analyzer-opt-analyze-nested-blocks`, and the deprecated flexible-array config, so the integration role is frontend option policing.
