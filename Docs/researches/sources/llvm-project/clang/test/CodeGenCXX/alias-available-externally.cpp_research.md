# Research: sources/llvm-project/clang/test/CodeGenCXX/alias-available-externally.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alias-available-externally.cpp`
- Purpose: Ensures Clang does not generate aliases to `available_externally` definitions for instantiated destructors.
- Key points: template `String<CharT>` has hidden always-inline destructor, `extern template struct String<char>;`, and `Foo` derives from `String<char>`; the check requires a real `linkonce_odr` destructor definition for `Foo`. Study note: this is about linkage/materialization choices under optimization, not destructor semantics.
