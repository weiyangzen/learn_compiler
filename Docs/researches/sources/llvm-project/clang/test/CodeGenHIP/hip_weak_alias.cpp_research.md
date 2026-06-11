# Research: sources/llvm-project/clang/test/CodeGenHIP/hip_weak_alias.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/hip_weak_alias.cpp`
- Purpose: host/device alias emission test for HIP, including weak aliases and mangled targets.
- Key items: host globals/functions `__HostFunc/__HostVar`, device `__One`, shared host+device `__Two`, constexpr `__Three`, overloads `__Four`; checks different alias emission on host vs device.
- Role/risk/study: good reference for how HIP splits host/device IR and how aliasing survives that split. Device also uses addrspace(1) `__hip_cuid_`.
