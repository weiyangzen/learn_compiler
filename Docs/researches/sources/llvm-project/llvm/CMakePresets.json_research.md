# Research: sources/llvm-project/llvm/CMakePresets.json

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/llvm/CMakePresets.json`
- Purpose: preset fragments for common LLVM CMake configurations.
- Important symbols/configuration: preset schema version `6`; hidden configure presets for shared libs, tests, assertions, `LLVM_ENABLE_PROJECTS=clang`, `clang;clang-tools-extra`, LTO, compile commands export, `BUILD_TESTING=false`, x86-only backend, and ASan via `LLVM_USE_SANITIZER=Address`.
- Dependencies: interpreted by CMake preset support; values map directly onto variables declared in the root `CMakeLists.txt`.
- Integration role: reusable configuration building blocks for developers or higher-level presets to compose.
- Risks: only hidden fragments are visible here, so this file alone does not describe a runnable full preset; drift can occur if root variable names or semantics change.
- Study notes: useful as a compact list of “blessed” high-value switches for common developer scenarios.
