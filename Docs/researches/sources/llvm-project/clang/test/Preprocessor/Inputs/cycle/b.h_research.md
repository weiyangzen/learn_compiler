# Research: sources/llvm-project/clang/test/Preprocessor/Inputs/cycle/b.h

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/Inputs/cycle/b.h`
Purpose: one side of the mutual include cycle, immediately including `a.h`. Integration role: simplest possible cycle edge. Risk: any include-guard insertion would defeat the intended test.
