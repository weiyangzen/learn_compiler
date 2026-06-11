# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-wait-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-wait-clause.c`
- Purpose: Sema rules for `wait` integer expressions and directive placement.
- Key symbols/config: Accepts bare `wait`, queue lists, and `devnum:` forms on `data`/`enter data`/`exit data`; rejects non-integer expressions (`struct NotConvertible`, arrays) and rejects `wait` on `host_data` and `loop`.
- Integration/risk/study notes: This file complements the AST wait test by defining integer-convertibility requirements. The loop rejection is also a cross-cutting rule reused elsewhere in loop-clause suites.
