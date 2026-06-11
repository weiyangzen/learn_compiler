# Research: sources/llvm-project/clang/test/OpenMP/target_map_ptr_and_star_local.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_ptr_and_star_local.cpp`
Purpose: same pointer-vs-pointee mapping coverage as the global test, but with local automatic `int *ptr`.

- Important symbols: local `ptr` in `f1`..`f4`.
- Main distinction from the global variant: base pointers are local SSA/storage values instead of the global symbol `@ptr`; checks confirm Clang still emits identical map-type tables and equivalent kernel behavior.
- `f1` validates mapping the pointer variable as a parameter object.
- `f2` validates pointee mapping plus `ATTACH`, with loads from the local pointer before filling the offload arrays.
- `f3` and `f4` ensure clause order does not perturb descriptor ordering or generated device-side access semantics.
- Dependencies: OpenMP target lowering, local-variable capture into offload entry descriptors, PCH stability.
- Integration role: catches bugs where local pointer lvalues and global pointers diverge in baseptr/ptr calculation or captured-argument passing.
- Risks/study notes: because checks are IR-structural and duplicated across variants, this file is useful for spotting regressions in capture lowering rather than runtime semantics alone.
