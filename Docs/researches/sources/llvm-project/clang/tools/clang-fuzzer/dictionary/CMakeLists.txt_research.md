# Research: sources/llvm-project/clang/tools/clang-fuzzer/dictionary/CMakeLists.txt

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/dictionary/CMakeLists.txt`
Purpose: builds a standalone dictionary generator for fuzzing. Important symbols/config: compiles `dictionary.c` with non-fuzzer flags via `CXX_FLAGS_NOFUZZ`. Dependencies/integration: emits token dictionaries consumed externally by libFuzzer/AFL runs. Risks/study notes: build intentionally avoids linking fuzzing runtime.
