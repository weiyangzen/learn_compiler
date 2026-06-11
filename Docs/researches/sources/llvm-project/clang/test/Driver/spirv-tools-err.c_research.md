# Research: sources/llvm-project/clang/test/Driver/spirv-tools-err.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/spirv-tools-err.c`
Purpose: negative test for missing SPIR-V Tools binaries. With `PATH=''`, the driver must diagnose absence of `spirv-as` and `spirv-link`; integration role is user-facing failure quality when external tools are unavailable. Risk: environment-sensitive but intentionally narrow.
