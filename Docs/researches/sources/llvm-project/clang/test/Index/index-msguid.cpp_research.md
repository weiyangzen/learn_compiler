# Research: sources/llvm-project/clang/test/Index/index-msguid.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-msguid.cpp`
MS-extension source-symbol relation test around GUID-bearing template arguments. `GUIDHolder` defaults a template non-type arg to `__uuidof(T)`, `GUIDInterface` supplies `__declspec(uuid(...))`, and `GUIDUse` derives from `GUIDHolder<GUIDInterface>`; the check focuses on destructor relationship output including the GUID-bearing USR. Integration depends on `-fms-extensions`.
