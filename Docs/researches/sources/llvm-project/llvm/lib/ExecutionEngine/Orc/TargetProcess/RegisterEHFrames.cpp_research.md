# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/RegisterEHFrames.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/RegisterEHFrames.cpp`
Purpose: registers and deregisters `.eh_frame` sections with the active unwinder/runtime, and exposes SPS wrappers for allocation actions. Important functions are `registerEHFrameSection`, `deregisterEHFrameSection`, `walkLibunwindEHFrameSection`, platform-specific `registerFrameWrapper` / `deregisterFrameWrapper`, and exported wrappers `llvm_orc_registerEHFrameSectionAllocAction` / `llvm_orc_deregisterEHFrameSectionAllocAction`. Dependencies include compiler config macros, dynamic symbol lookup fallback, and wrapper-function utilities. Risks/study notes: libgcc vs libunwind behavior diverges materially, Apple/libunwind paths require per-FDE walking, and runtime symbol discovery for `__register_frame` may fail on some toolchain combinations.
