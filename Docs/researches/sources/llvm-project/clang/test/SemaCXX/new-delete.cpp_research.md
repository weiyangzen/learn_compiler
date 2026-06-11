# Research: sources/llvm-project/clang/test/SemaCXX/new-delete.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-delete.cpp`
Broad semantic regression test for `new` / `delete` across C++98 through C++2c, also duplicated under `-fexperimental-new-constant-interpreter`. Key symbols are the intentionally overloaded allocation/deallocation operators (`S`, `U`/`V`, `X*` classes, `PairedDelete`, `PR*` namespaces) plus version-tagged `expected-*` diagnostics; it integrates with Clang Sema rules for overload lookup, placement new, array bounds, inaccessible ctors/dtors, destroying delete selection, incomplete/abstract types, and diagnostic text stability. Main risks are diagnostic brittleness, standard-version splits (`cxx17`, `cxx20`, `since-cxx26`), and subtle behavior coupling between overload resolution, access control, constexpr evaluation, and delete pairing.
