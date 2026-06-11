# Research: sources/llvm-project/clang/test/SemaOpenACC/routine-construct-clauses.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/routine-construct-clauses.cpp`
Purpose: negative/positive semantic coverage for OpenACC `routine` clause combinations. Important symbols: `Func*`, `HasFuncs`, `DependentT`, namespaces `FigureDupesAllowedAroundDeviceType`, `BindDupes`, `OtherDupes`, `GH192245`; they drive diagnostics for `gang/worker/vector/seq`, `bind`, `nohost`, `device_type`/`dtype`, and `gang(dim:...)`. Dependencies: `-fopenacc -verify` and Clang’s `expected-error`/`expected-note` harness. Integration role: pins SemaOpenACC rules for clause exclusivity, per-`device_type` coverage, template instantiation, and duplicate-bind tracking across declarations. Risks: diagnostic wording/location is heavily asserted, so parser or note-order changes will churn this file; the large matrix can hide missing edge cases by repetition. Study notes: the core invariants are “exactly one execution mode per applicable device_type region”, “`bind` uniqueness across visible routine directives”, and “`gang` on `routine` only permits `dim`, constant 1..3”.
