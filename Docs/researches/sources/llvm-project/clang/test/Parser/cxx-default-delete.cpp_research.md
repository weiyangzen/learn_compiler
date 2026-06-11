# Research: sources/llvm-project/clang/test/Parser/cxx-default-delete.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-default-delete.cpp`
- Purpose: checks misuse and valid use of `= delete` / `= default` in C++11.
- Key items: globals `i`..`t`, `struct foo`, `baz`, `quux`, `attrs`.
- Role / risks / notes: parser must classify deleted/defaulted definitions as function-only, and reserve `default` mostly for special members.
