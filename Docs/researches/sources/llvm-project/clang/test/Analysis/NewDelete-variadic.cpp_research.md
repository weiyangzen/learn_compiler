# Research: sources/llvm-project/clang/test/Analysis/NewDelete-variadic.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete-variadic.cpp`
Checks that custom variadic placement `operator new`/`new[]` are treated as non-owning placement forms. It defines `operator new(std::size_t, X, ...)` and corresponding array form, then expects no warnings on direct/operator syntax. Integration role is allocator classification by signature.
