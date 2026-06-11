# Research: sources/llvm-project/clang/test/CodeGenCXX/new_hot_cold.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new_hot_cold.cpp`
Purpose: tests special `operator new` overloads taking `__hot_cold_t` and verifies only implicit new-expressions receive builtin allocator attributes, while declarations remain `nobuiltin`. Important symbols are the various scalar/array/nothrow/aligned overloads and functions `hot_cold_new*`. Dependencies/integration: aligned allocation enabled plus attribute inference on builtin allocation calls. Risks/study notes: the key distinction is explicit `operator new(...)` call vs `new (...) T` syntax.
