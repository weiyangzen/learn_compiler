# Research: sources/llvm-project/clang/tools/clang-format/fuzzer/CMakeLists.txt

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-format/fuzzer/CMakeLists.txt`
Purpose: build recipe for a standalone `clang-format-fuzzer`. Important symbols/config: optionally injects `-fsanitize=fuzzer`, builds `ClangFormatFuzzer.cpp`, links `${CLANG_FORMAT_LIB_DEPS}` plus `${LLVM_LIB_FUZZING_ENGINE}`. Dependencies/integration: reuses the same format libraries as the main tool, but in a libFuzzer harness. Risks/study notes: sanitizer/fuzzer engine selection is fully build-time; fuzz target is excluded from default builds.
