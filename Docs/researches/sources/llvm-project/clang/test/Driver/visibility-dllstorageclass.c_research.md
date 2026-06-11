# Research: sources/llvm-project/clang/test/Driver/visibility-dllstorageclass.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/visibility-dllstorageclass.c`
Detailed precedence/forwarding test for Windows Itanium `-fvisibility-from-dllstorageclass` and its per-category suboptions (`dllexport`, `nodllstorageclass`, extern variants). It covers last-option-wins behavior, “keep” support, and unused-argument warnings when the master switch is absent. Good study file for option dependency modeling.
