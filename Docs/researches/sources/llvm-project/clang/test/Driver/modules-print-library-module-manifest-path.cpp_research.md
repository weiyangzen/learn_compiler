# Research: sources/llvm-project/clang/test/Driver/modules-print-library-module-manifest-path.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-print-library-module-manifest-path.cpp`
- Purpose: tests `-print-library-module-manifest-path` across libc++, libstdc++, Linux-style and macOS-style layouts, and `-nostdlib`.
- Important configuration: manifest should print only when matching runtime library files are discoverable; uses separate FileCheck files embedded via split sections.
- Dependencies/integration: tightly coupled to library-search heuristics relative to `-resource-dir` and target triple.
- Risks/study notes: this is a discovery-path test, so alternative valid paths are tolerated in one check (`libcxx-no-shared-lib.cpp`).
