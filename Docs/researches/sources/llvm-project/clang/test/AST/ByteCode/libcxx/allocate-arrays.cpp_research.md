# Research: sources/llvm-project/clang/test/AST/ByteCode/libcxx/allocate-arrays.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/libcxx/allocate-arrays.cpp`
libc++-style regression reproducing a bug where constexpr allocation of arrays returned the wrong pointer base. A minimal `allocator`, `initializer_list`, and `vector<T>` are provided, and `constexpr vector<vector<int>> ints = {{3}, {4}}` is expected to fail with a heap-allocation note; role is interpreter/lifetime correctness for nested heap allocations and array element pointers.
