# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-finalize-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-finalize-clause.c`
- Purpose: Sema legality test for `finalize`.
- Key symbols/config: Rejects `finalize` on `data`, `enter data`, and `host_data`; accepts it on `exit data copyout(I)`.
- Integration/risk/study notes: The comment states the intended rule directly: valid only on `exit data`, otherwise no extra semantics. This file is mostly directive-placement coverage.
