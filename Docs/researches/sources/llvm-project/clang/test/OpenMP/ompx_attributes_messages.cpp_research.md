# Research: sources/llvm-project/clang/test/OpenMP/ompx_attributes_messages.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/ompx_attributes_messages.cpp`
- Purpose: semantic diagnostics coverage for `ompx_attribute` clause parsing and allowed attribute subsets.
- Key configuration: `-verify=expected -Wuninitialized`; high error limit to capture many malformed cases in one run.
- Important symbols: `bad()` contains invalid directive placement (`target data`), empty attributes, ignored attributes (`pure`, `const`), arity errors, malformed syntax, non-ICE arguments, negative `launch_bounds`, and invalid min/max ordering.
- Dependencies/integration: targets OpenMP parser/Sema plumbing rather than codegen.
- Risks/study notes: useful map of accepted extension surface: only `amdgpu_flat_work_group_size`, `amdgpu_waves_per_eu`, and `launch_bounds` are meaningful.
