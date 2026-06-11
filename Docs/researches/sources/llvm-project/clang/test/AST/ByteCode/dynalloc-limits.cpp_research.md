# Research: sources/llvm-project/clang/test/AST/ByteCode/dynalloc-limits.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/dynalloc-limits.cpp`
Tests constexpr dynamic-allocation limits under `-fconstexpr-steps=1024` and `-Wvla`. Important pieces are a minimal `std::allocator`/`construct_at`, container `S<T>` that allocates `N` elements and constructs them, LP64 overflow case `~0UL`, step-limit overflow at `1025`, and stack-array allocation via template `stack_array<N>`; integration-wise it exercises allocator-path diagnostics and the shared array-size limit machinery for heap and stack allocations.
