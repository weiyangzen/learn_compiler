# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p2-places-1z.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p2-places-1z.cpp`
- C++17-only acceptance test showing that exception specifications may appear on any function declarator, including nested pointer declarators, template parameters, and `decltype` uses. It expects no diagnostics.
- Key symbols are `fp`, `fpp`, `h`, template `B<void() noexcept>`, and `new decltype(f)**`. Integration is parser/type-system evolution across standards; study note is that this contrasts directly with the pre-C++17 rejection cases in `p2-places.cpp`.
