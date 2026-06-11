# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-device_type-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-device_type-clause.c`
- Purpose: Sema rules for parsing and ordering `device_type`/`dtype` on `loop`.
- Key symbols/config: Validates identifier parsing, multiple architectures, syntax errors for bad tokens/macros, and the restricted set of clauses allowed after `device_type` (`collapse`, `gang`, `worker`, `vector`, `seq`, `independent`, `auto`, `tile`). It rejects most data/runtime clauses, and for some loop-specific clauses (`private`, `reduction`) emits the stronger “may not follow a 'device_type' clause” ordering diagnostic.
- Integration/risk/study notes: This is the loop-specific counterpart to the data `device_type` ordering test. It is useful for understanding that loop directive parsing keeps a device-type subregion with both syntax and clause-admission constraints.
