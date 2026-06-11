# Research: sources/llvm-project/clang/tools/clang-fuzzer/ClangObjectiveCFuzzer.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/ClangObjectiveCFuzzer.cpp`
Purpose: Objective-C variant of the plain byte-oriented Clang fuzzer. Important symbols/config: same harness shape as `ClangFuzzer.cpp`, but passes `./test.m` to force Objective-C parsing. Dependencies/integration: shares the same `HandleCXX` compilation path, changing only inferred input language. Risks/study notes: harness coverage differences depend almost entirely on filename-based language selection.
