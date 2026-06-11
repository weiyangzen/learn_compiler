# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StringChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StringChecker.cpp`
- Purpose: checks `std::basic_string` construction from `const char *` and reports null-pointer arguments.
- Important symbols/configuration: `StringChecker`, `BT_Null`, cached `StringConstCharPtrCtor`, and `TwoParamStdStringCtor` call description for the 2-arg constructor shape.
- Dependencies: `CallEvent`, `CheckerContext`, `CallDescription`, and analyzer assumption splitting.
- Integration role: `check::PreCall` only; recognizes the correct overload by excluding the `(const char*, size_t)` form and constrains/report-null on the first argument.
- Risks: very narrow scope; only this constructor family is modeled. `SizeTypeTy` exists but is unused in this snippet.
- Study notes: overload filtering is semantic-lite but practical: pointer first arg plus second arg not equal to `size_t`.
