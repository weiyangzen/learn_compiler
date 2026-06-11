# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/function-templates.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/function-templates.cpp`
- Purpose: constrained function overload ordering and ambiguity test.
- Key symbols: overload sets `a`..`g`, concepts `C1`..`C4`, `BiggerThan`, `BiggerThanInt`, and regression `h(X<0>{})`. Integration role is subsumption-based overload resolution among constrained function templates; risk/study: similar but non-equivalent constraint expressions remain ambiguous.
