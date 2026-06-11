# Research: sources/llvm-project/clang/include/clang/Basic/PragmaKinds.h

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/PragmaKinds.h`
- Purpose: small enum header classifying parsed pragma forms: MSVC `#pragma comment`, `ms_struct`, `float_control`, and `#pragma clang fp`. Symbols like `PCK_Lib`, `PFC_Push`, and `PFK_Contract` are parse-time tags rather than behavior implementations.
- Dependencies/integration/risk: no external dependencies beyond namespace scope; intended as a shared contract between parser/semantic/diagnostic code. Main risk is enum drift: adding pragma spellings elsewhere without updating these enums creates incomplete switch handling or misclassified pragmas.
