# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pointer-access.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pointer-access.cpp`
Purpose: tests auxiliary rewrites needed after converting pointers/arrays, especially `.data()` insertion in comparisons and function-call arguments. Covered contexts include null checks, comparisons between one or two unsafe buffers, calls with one or two pointer parameters, lambda bodies, array arguments, lambda captures (currently unsupported), pointer comparison/distance with hardened arrays, and safe call sites that should not be rewritten. Integration role is bridging safe wrappers with remaining raw-pointer APIs. Study note: captures remain a known gap even when the captured pointer itself is otherwise fixable.
