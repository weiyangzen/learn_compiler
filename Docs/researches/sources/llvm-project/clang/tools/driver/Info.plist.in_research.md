# Research: sources/llvm-project/clang/tools/driver/Info.plist.in

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/driver/Info.plist.in`
Purpose: template plist embedded into the clang binary on Apple platforms.

Important symbols/configuration: placeholders `@TOOL_INFO_UTI@`, `@TOOL_INFO_NAME@`, `@TOOL_INFO_VERSION@`, and `@TOOL_INFO_BUILD_VERSION@` are filled from CMake. It defines bundle metadata only.

Dependencies/integration: consumed by `configure_file` and linked into `__TEXT,__info_plist` in the driver CMake logic.

Risks/study notes: no code logic here, but packaging/version display on Apple depends on these substitutions staying consistent with CMake variables.
