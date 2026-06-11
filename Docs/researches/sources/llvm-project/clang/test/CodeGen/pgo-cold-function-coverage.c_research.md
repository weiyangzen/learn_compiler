# Research: sources/llvm-project/clang/test/CodeGen/pgo-cold-function-coverage.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pgo-cold-function-coverage.c`
Purpose: checks `-fprofile-generate-cold-function-coverage` interaction with sample-profile input, especially that only uncovered/cold functions get counters while profile filename is rewritten to the requested directory. Important symbols are `foo`, `bar`, and the split-file embedded profile; dependencies are sample profile parsing and IRPGO runtime globals. Integration role: covers policy around selectively instrumenting cold functions; risk is that small pass-order or profile interpretation changes alter which function gets `__profc_*`.
