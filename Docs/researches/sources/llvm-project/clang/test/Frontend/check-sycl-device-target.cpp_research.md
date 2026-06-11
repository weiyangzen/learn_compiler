# Research: sources/llvm-project/clang/test/Frontend/check-sycl-device-target.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/check-sycl-device-target.cpp`
Purpose: validates allowed triples for `-fsycl-is-device`. Symbols/config: invalid `x86_64-unknown-unknown`, valid `spirv64-unknown-unknown` and default checks. Deps/integration: SYCL frontend target validation. Risks/study: device compilation must reject host triples early.
