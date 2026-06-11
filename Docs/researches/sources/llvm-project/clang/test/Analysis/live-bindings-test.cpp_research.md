# Research: sources/llvm-project/clang/test/Analysis/live-bindings-test.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/live-bindings-test.cpp`
- Purpose: tests dead-store/liveness handling for structured bindings, including globals, references, pointer reads, and user-defined tuple-like decomposition.
- Key configuration: C++17, `core,deadcode`.
- Important symbols: `GetNumbers`, `used_binding`, `unused_binding_*`, globals `globalA`..`globalD`, and custom tuple protocol for `Mytuple`.
- Dependencies: minimal local `std` tuple machinery declarations to enable structured binding decomposition without full headers.
- Integration role: checks that the analyzer treats the decomposed binding as a single initialized value for dead-store warnings while still tracking per-name uses.
- Risks/study notes: copy from parameter `S s` is intentionally not warned because copy constructors may have side effects.
