# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-wait-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-wait-clause.cpp`
Purpose: C++ `wait` validation for explicit-only and ambiguous integral conversions plus dependent/member cases. Important symbols/config: `ExplicitConvertOnly`, `AmbiguousConvert`, `HasInt` static members `ACValue`/`EXValue`, template `TestInst<T>`, and invalid `queues` identifier parsing case. Dependencies/integration: checks OpenACC integer-expression rules beyond plain C++, including rejection of explicit conversions unless written explicitly and ambiguity diagnostics across integral targets. Risks/study notes: high-value for conversion policy; shows OpenACC uses stricter “integer expression” rules than generic contextual conversion.
