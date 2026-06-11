# Research: sources/llvm-project/clang/test/OpenMP/debug-info-kmpc.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/debug-info-kmpc.cpp`
Purpose: minimal device-side debug-info regression ensuring runtime helper calls still carry `!dbg` attachments. Important symbols are `bar()` and `foo()` with nested `target teams` then `parallel`. Dependencies are host/device OpenMP compilation, host IR import (`-fopenmp-host-ir-file-path`), AMDGPU target lowering, and debug info kind `constructor`. Integration role: specifically checks that the emitted `__kmpc_global_thread_num` call on the device side is tagged with debug metadata. Study note: this is narrow but important because runtime helper calls often get introduced late in lowering and can lose source locations.
