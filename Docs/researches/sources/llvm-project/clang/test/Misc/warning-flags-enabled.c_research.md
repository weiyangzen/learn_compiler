# Research: sources/llvm-project/clang/test/Misc/warning-flags-enabled.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/warning-flags-enabled.c`
`diagtool show-enabled` coverage for default warnings, level markers, subgroup enablement (`-Wenum-conversion`, `-Wshift-op-parentheses`), and `-Werror`/fatal display. No code symbols beyond the file-as-input handle. Risk/study: warning-group taxonomy changes will break goldens.
