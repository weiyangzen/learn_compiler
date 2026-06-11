# Research: sources/llvm-project/clang/test/Modules/var-init-side-effects-modulemap.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/var-init-side-effects-modulemap.cpp`
- Purpose: module-map based regression around inline variable initialization side effects and inclusion order inside headers/modules.
- Important symbols/configuration: `Foo.h` defines `class foo` with static inline `foo::var`; `Bar.h` and `Baz.h` both reference `foo::var`, and `Baz.h` includes `Bar.h`; test TU just imports `Baz`.
- Dependencies/integration: synthetic module map defines separate modules `Foo`, `Bar`, and `Baz`.
- Risks/study notes: this checks that referencing an inline variable with a nontrivial initializer through multiple modular headers does not cause duplicate or misordered semantic work.
