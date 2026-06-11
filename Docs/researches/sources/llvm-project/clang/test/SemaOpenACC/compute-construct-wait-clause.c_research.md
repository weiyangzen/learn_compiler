# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-wait-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-wait-clause.c`
Purpose: C semantic validation for compute `wait`, including bare `wait`, queue lists, `devnum`, and combined tagged forms. `uses` checks integer-type requirements for each slot, including array and struct failures, and rejects `wait` on `loop`; dependencies are the `-verify` harness and standard expression typing. Integration role: defines the special grammar for tagged wait-argument lists. Risk: parser changes around `devnum:`/`queues:` punctuation are likely to surface here first.
