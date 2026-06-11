# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenMP/emit-device-functions.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/emit-device-functions.cpp`
Purpose: compares CIR, CIR-to-LLVM, and original Clang LLVM emission for OpenMP target-device filtering of functions. Important symbols: `regular_func`, `caller`, `S` ctor/dtor, `host_only_func`, `host_device_type_func`, `transitive_callee`, `calls_transitive`. Dependencies/integration: ties CIR emission policy to existing `CGOpenMPRuntime` behavior on `-fopenmp-is-target-device`. Risks/study notes: test is about which functions are emitted, not just annotations; it guards transitive reachability and host-only suppression.
