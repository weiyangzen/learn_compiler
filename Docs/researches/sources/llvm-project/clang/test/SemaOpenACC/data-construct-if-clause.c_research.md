# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-if-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-if-clause.c`
- Purpose: Sema coverage for duplicate `if` clauses across all data-family directives.
- Key symbols/config: `Foo` emits valid single-`if` forms, then duplicate-`if` cases on `data`, `enter data`, `exit data`, and `host_data`, each expecting a duplicate-clause error plus previous-clause note.
- Integration/risk/study notes: This is a pure uniqueness check. It documents that `if` is accepted on all four constructs in this family, but at most once.
