# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-default-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-default-clause.c`
- Purpose: Sema validation for `default` clause values, duplication, and directive legality.
- Key symbols/config: `-verify` enforces only `present`/`none` as legal arguments, rejects duplicates on one `data` directive, and rejects `default` on `enter data`, `exit data`, and `host_data`.
- Integration/risk/study notes: This is the minimal semantic contract for default-clause parsing and directive placement. It also checks that construct-level “at least one required clause” diagnostics still fire when `default` is invalid.
