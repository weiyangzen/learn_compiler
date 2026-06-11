# Research: sources/llvm-project/clang/test/Parser/cxx-attributes-missing-with-semi-before-closing.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-with-semi-before-closing.cpp`
- Purpose: malformed top-level attribute with stray `;` before `]]`.
- Key items: `[[fallthrough;]]` should produce missing `]` and bad `unqualified-id`.
- Role / risks / notes: useful for attribute-list tokenization around semicolons, not semantics.
