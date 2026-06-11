# Research: sources/llvm-project/clang/test/ParserOpenACC/parse-constructs.cpp

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/ParserOpenACC/parse-constructs.cpp`
Purpose: C++ `routine` construct coverage for qualified names, overload sets, templates, class members, privacy, and lambdas. Important symbols: `NS::foo`, `NS::templ`, `NS::C::private_mem_func`, `NS::C::public_mem_func`, local lambda `x`. Integration role: verifies OpenACC routine name lookup uses C++ semantic rules rather than C-like identifier lookup. Risks/study notes: many failures are about name classification (`value`, overload set, access control), so this file is useful when debugging semantic lookup in pragma parsing.
