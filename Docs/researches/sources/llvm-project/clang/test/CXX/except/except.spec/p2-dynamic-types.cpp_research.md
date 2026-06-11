# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p2-dynamic-types.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p2-dynamic-types.cpp`
- Validates which types may appear in dynamic exception specifications. Incomplete types, references to them, and `void` are rejected, while `void*` is allowed; template instantiation errors are intentionally not suppressed.
- `Incomplete`, `TEx`, and `DR437` / `DR437_out` are the anchor symbols. Integration role is old-style dynamic-spec semantic checking; useful as a compact map of “complete type required except pointer-to-void”.
