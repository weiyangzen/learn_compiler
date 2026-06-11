# Research: sources/llvm-project/clang/test/SemaOpenACC/routine-construct.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/routine-construct.cpp`
Purpose: validates what entities a `#pragma acc routine` may name and the function-body restrictions it imposes. Important symbols: `SameFunc`, `NoMagicStatic*`, lambdas `Lambda*`, overloaded `ambig_func*`, templates `templ_func*`, class `S`, dependent template `DepS`, and `TemplFunc`/`DepRefersToT`; static local variables are the main forbidden body feature. Dependencies: `-fopenacc -verify`; relies on name lookup, overload resolution, template instantiation, and lambda handling. Integration role: guards entity binding from pragma syntax into AST/Sema, including member functions, static members, lambdas, dependent names, and warnings for a named routine not matching the following declaration. Risks: many diagnostics depend on deferred template instantiation and error recovery, so regressions can shift notes or duplicate errors. Study notes: read this as two themes: “what counts as a routine target” and “once marked, the function/lambda body cannot contain statics”.
