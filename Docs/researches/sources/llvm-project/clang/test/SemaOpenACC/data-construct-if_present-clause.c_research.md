# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-if_present-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-if_present-clause.c`
- Purpose: Sema legality test for `if_present`.
- Key symbols/config: Rejects `if_present` on `data`, `enter data`, and `exit data`; accepts `host_data use_device(I) if_present`.
- Integration/risk/study notes: The file is intentionally minimal and serves as placement coverage for a host-data-only clause.
