# Research: sources/llvm-project/clang/test/Modules/no-implicit-builds.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-implicit-builds.cpp`
Purpose/role: validates behavior when implicit module building is disabled. Important symbols/configuration: driver `-###` must omit auto cache path under `-fno-implicit-modules`; compiling source that needs `b.h` should error if `b` is absent or only cached; explicitly providing `%t/b.pcm` via `-fmodule-file` must work. Dependencies/integration: `%S/Inputs/no-implicit-builds/b.modulemap` / `b.h`. Risks/study notes: separates “implicit module maps enabled” from “implicit module builds allowed”.
