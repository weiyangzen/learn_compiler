# Research: sources/llvm-project/clang/test/CIR/CodeGen/new-null.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new-null.cpp`
- Purpose: verifies null-checking for `nothrow` new before initialization and cleanup.
- Important symbols/configuration: custom `std::nothrow_t`, `operator new(size_t, const nothrow_t&)`, `operator delete(void*, const nothrow_t&)`, `struct S`; tests `test_nothrow_new` and `test_nothrow_new_init`.
- Dependencies/integration: connects nothrow allocation semantics to constructor/store suppression on null and to delete-on-exception only for non-null allocations.
- Risks/study notes: this is a correctness guard against constructing into or storing through null; CIR expresses the result as a `cir.select` between the loaded allocated pointer and typed null.
