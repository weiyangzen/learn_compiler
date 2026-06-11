# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-bind.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-bind.cpp`
Purpose: C++ counterpart to routine-bind testing, extended to overloaded signatures, member functions, cv/ref qualifiers, static members, and lambdas. Important symbols: `Func1`..`Func12`, `HasFuncs`, `hasLambdas`; checks hardcode Itanium manglings for bound symbol synthesis such as implicit `this` parameters and lambda closure types. Dependencies/integration: exercises C++ name mangling interaction with OpenACC routine bind lowering in CIR. Risks/study notes: this is highly ABI-sensitive; any mangling or method-qualifier lowering change will break checks, which makes it useful for ABI regression detection.
