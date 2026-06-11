# Research: sources/llvm-project/llvm/benchmarks/CMakeLists.txt

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/llvm/benchmarks/CMakeLists.txt`
- Purpose: registers LLVM benchmark executables and their shared link requirements.
- Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `AsmParser`, `Core`, `DebugInfoDWARF`, `SandboxIR`, `Support`; `add_benchmark(...)` entries mark benchmark sources with `PARTIAL_SOURCES_INTENDED`; `RuntimeLibcallsBench` optionally gets generated sample-symbol data.
- Dependencies: relies on benchmark helper macros, host tools `llvm-nm` and `llc`, and the benchmark library/subsystem configured in the top-level build.
- Integration role: build glue between standalone benchmark sources and the LLVM benchmark target set; also arranges precomputed input generation for `RuntimeLibcallsBench`.
- Risks: sample-data generation is skipped when `LLVM_TOOL_LLVM_DRIVER_BUILD` is on or host tools are missing, so runtime-libcall benchmark coverage becomes environment-dependent.
- Study notes: `PARTIAL_SOURCES_INTENDED` suggests these source files are intentionally incomplete without CMake-provided link context; benchmark inputs can be synthesized at build time, not just runtime.
