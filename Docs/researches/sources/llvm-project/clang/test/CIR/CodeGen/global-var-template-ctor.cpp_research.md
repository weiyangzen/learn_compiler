# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-var-template-ctor.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-var-template-ctor.cpp`
- Purpose: regression test that variable templates with non-constexpr constructors no longer crash CIR region verification.
- Important symbols: `FixedInt<N>`, variable template `fix<N>`, `test()`.
- Dependencies/integration: checks that instantiated globals `_ZL3fixILi1EE` and `_ZL3fixILi2EE` are emitted and usable from `test`.
- Risks/study notes: intentionally shallow on behavior; the main value is protecting the ctor-region verifier from malformed multi-block construction.
