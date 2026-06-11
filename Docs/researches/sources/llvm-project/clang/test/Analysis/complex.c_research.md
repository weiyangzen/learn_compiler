# Research: sources/llvm-project/clang/test/Analysis/complex.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/complex.c`
Exercises GNU complex-number accessors `__real__` and `__imag__` on pointers cast to integers and on complex scalar types. `f1` checks feasibility reasoning for imaginary/real parts of pointer casts; `complexFloat` and `complexInt` document the analyzer’s current imprecision after writes to complex parts. Risk/study note: reads and writes to complex subcomponents remain modeled as `UNKNOWN`.
