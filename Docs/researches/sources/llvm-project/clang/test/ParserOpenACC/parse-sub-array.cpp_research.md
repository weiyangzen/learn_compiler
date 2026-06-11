# Research: sources/llvm-project/clang/test/ParserOpenACC/parse-sub-array.cpp

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/ParserOpenACC/parse-sub-array.cpp`
Purpose: C++ parser coverage for OpenACC sub-array syntax inside `private(...)`, including omitted bounds, dependent indices, and malformed triple-colon-like forms. Important symbols: `TemplFunc<T, I, IPtr>`, `array`, `array2`, `t`, `IPtr`. Integration role: isolates sub-array grammar and its interaction with C++ dependent names. Risks/study notes: diagnostics distinguish parse failures (`expected ']'`, `expected unqualified-id`) from semantic misuse, which matters when changing tokenization around `:` and `::`.
