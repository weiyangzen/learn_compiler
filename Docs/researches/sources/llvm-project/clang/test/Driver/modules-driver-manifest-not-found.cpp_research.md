# Research: sources/llvm-project/clang/test/Driver/modules-driver-manifest-not-found.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-manifest-not-found.cpp`
- Purpose: checks the remark emitted when no standard-library modules manifest can be discovered.
- Important configuration: `-nostdlib` plus `-fmodules-driver -Rmodules-driver` should print a specific “manifest file not found” remark.
- Dependencies/integration: driver diagnostics only.
- Risks/study notes: important baseline for tests that intentionally run without libc++/libstdc++ manifests.
