# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p2-places.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p2-places.cpp`
- Pre-C++17 placement rules for dynamic and `noexcept` specifications. It enumerates where specs are valid (functions, single-level function pointers, parameters) and where they are rejected (typedefs, deeper pointer nesting).
- Namespaces `dyn` and `noex` mirror each other for old and new syntax. Integration is parser/type declarator validation; study value comes from the side-by-side before/after language-rule comparison with `p2-places-1z.cpp`.
