# Research: sources/llvm-project/clang/test/Modules/merge-fn-prototype-tags.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-fn-prototype-tags.c`
Purpose/role: verifies tags declared inside function prototypes merge correctly across modules and textual inclusion. Important symbols/configuration: includes `c.h` and defines `void mmalloc_attach(void) { struct stat sbuf; }`. Dependencies/integration: `%S/Inputs/merge-fn-prototype-tags` both with and without modules. Risks/study notes: C tag scope inside prototypes is a classic corner case for serialization.
