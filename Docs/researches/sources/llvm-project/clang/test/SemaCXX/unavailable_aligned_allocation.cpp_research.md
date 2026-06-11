# Research: sources/llvm-project/clang/test/SemaCXX/unavailable_aligned_allocation.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unavailable_aligned_allocation.cpp`
- Purpose: validates diagnostics for aligned allocation / deallocation when the target OS or deployment version lacks replaceable aligned allocation support.
- Important symbols/config: many `RUN` lines vary triple, standard mode, and flags `-faligned-alloc-unavailable` / `-faligned-allocation`; custom declarations for aligned `operator new/delete`, `std::align_val_t`, and overaligned types `OveralignedS` / `OveralignedS2`.
- Dependencies/integration: ties semantic selection of allocation/deallocation functions to target availability rules, deployment-version gating, deleting destructors, explicit `operator new/delete`, and user-provided replacements.
- Risks/study notes: subtle distinction between replaceable aligned operators, builtins, explicit calls, nothrow overloads, sized delete, and user-defined aligned operators. This is ABI- and platform-sensitive, especially for Apple OS version checks and z/OS unavailability.
