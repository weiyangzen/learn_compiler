# Research: sources/llvm-project/clang/test/Driver/save-stats.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/save-stats.c`
Purpose: checks how `-save-stats` chooses stats filenames and forwards plugin options under normal compilation, object mode, LTO, AIX, and environment-variable control. Key configs are `-save-stats`, `-save-stats=cwd|obj`, invalid values, `CC_PRINT_INTERNAL_STAT{,_FILE}`, and linker plugin options like `-plugin-opt=stats-file=...`; integration role is tying driver path derivation to both cc1 and linker-plugin consumers. Risk: path formatting and output-name derivation are easy places for regressions, especially with linker flags preceding inputs.
