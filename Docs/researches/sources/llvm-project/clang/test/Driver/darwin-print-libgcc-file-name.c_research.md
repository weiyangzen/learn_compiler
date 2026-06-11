# Research: sources/llvm-project/clang/test/Driver/darwin-print-libgcc-file-name.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-print-libgcc-file-name.c`
Purpose: checks Darwin `-print-libgcc-file-name` maps to compiler-rt platform libraries across macOS, device, simulator, and sanitizer modes. Role: legacy GCC-style query API backed by compiler-rt selection. Risk: runtime basename mapping per platform must stay stable.
