# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-no_create-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-no_create-clause.c`
- Purpose: Sema diagnostics for `no_create`.
- Key symbols/config: Accepts scalar/pointer/array/member references and sub-arrays; rejects arbitrary expressions, invalid sub-array inference/bounds, bad casts, and illegal use on `exit data`, `enter data`, or `host_data`.
- Integration/risk/study notes: This is mostly shared operand-shape coverage plus directive-placement rules. Since there are no modifiers here, it isolates raw object validation behavior.
