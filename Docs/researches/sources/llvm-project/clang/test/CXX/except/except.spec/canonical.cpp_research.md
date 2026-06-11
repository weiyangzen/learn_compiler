# Research: sources/llvm-project/clang/test/CXX/except/except.spec/canonical.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/canonical.cpp`
- PR10087 regression ensuring canonical type machinery does not conflate exception specifications from unrelated templates. It builds minimal `std`-like types whose constructors use dependent `noexcept(...)`.
- Important symbols are `_is_nothrow_constructible`, `basic_string`, and `__map_value_compare` with out-of-class definitions repeating the same dependent `noexcept`. The test has `expected-no-diagnostics`; integration role is semantic type canonicalization rather than user-facing diagnostics.
