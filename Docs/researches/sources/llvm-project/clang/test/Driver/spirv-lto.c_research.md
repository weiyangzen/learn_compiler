# Research: sources/llvm-project/clang/test/Driver/spirv-lto.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/spirv-lto.c`
Purpose: tests SPIR-V support for `-flto` with source and object inputs, and rejection when combined with `--sycl-link`. Important tools are `llvm-lto` and a simple phase graph ending in a linker image, with `-enable-lto-internalization=false` explicitly checked. Risk: LTO for non-native targets is easy to regress in tool selection and compatibility checks.
