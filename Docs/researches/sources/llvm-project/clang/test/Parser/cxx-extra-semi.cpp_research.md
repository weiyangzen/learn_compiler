# Research: sources/llvm-project/clang/test/Parser/cxx-extra-semi.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-extra-semi.cpp`
- Purpose: warning/fix-it coverage for extra semicolons in classes, unions, and namespace/file scope.
- Key items: class `A`, union `B`, multiple RUN lines including `-fixit`.
- Role / risks / notes: parser accepts syntax; diagnostics layer distinguishes pedantic vs `-Wextra-semi` behavior and fix-it stability.
