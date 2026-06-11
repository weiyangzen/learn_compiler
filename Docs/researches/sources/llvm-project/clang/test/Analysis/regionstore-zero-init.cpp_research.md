# Research: sources/llvm-project/clang/test/Analysis/regionstore-zero-init.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/regionstore-zero-init.cpp`
Purpose: single-case regression proving zero-initialized `new[]` is modeled as zero-filled. It checks value initialization through RegionStore after dynamic array allocation.

Important symbols/configuration: `new int[10]{}` and `clang_analyzer_eval(*p == 0)` are the whole test. `delete[] p` avoids unrelated leak noise.

Dependencies/integration role: depends on `core` and `debug.ExprInspection`. It anchors C++ value-initialization semantics for heap arrays.

Risks/study notes: tiny but important for distinguishing default-initialized vs value-initialized arrays. Any allocator/object-init modeling change that drops zero-initialization will break this immediately.
