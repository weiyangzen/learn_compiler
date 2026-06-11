# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-auto_seq_independent-clauses.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-auto_seq_independent-clauses.c`
- Purpose: Large Sema matrix for `auto`, `seq`, and `independent` interactions plus loop-clause admission.
- Key symbols/config: Checks mutual exclusion/duplication among the three clauses, then enumerates nearly every other OpenACC clause to classify it as accepted or rejected on `loop`; also covers order-insensitive variants, clause combinations with `gang`/`worker`/`vector`, and legal clauses like `private`, `reduction`, `collapse`, `tile`, `device_type`, `dtype`.
- Integration/risk/study notes: This is effectively the loop-clause policy table in test form. The biggest study value is seeing which diagnostics are generic “not valid on 'loop'” versus combination errors keyed to previous clauses.
