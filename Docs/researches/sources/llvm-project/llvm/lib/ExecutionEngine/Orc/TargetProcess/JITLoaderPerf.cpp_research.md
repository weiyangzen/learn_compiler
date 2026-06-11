# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/JITLoaderPerf.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/JITLoaderPerf.cpp`
Purpose: Linux-only perf JIT dump writer for code/debug/unwind metadata, with unsupported-OS stubs elsewhere. Important pieces are `PerfState`, record structs, `registerJITLoaderPerfStartImpl`, `registerJITLoaderPerfImpl`, `registerJITLoaderPerfEndImpl`, `OpenMarker`, `FillMachine`, and the three exported wrappers. Dependencies include ORC shared perf structs, `/proc/self/exe`, filesystem helpers, `mmap`, timestamps, and a global mutex/optional state. Risks/study notes: all output is process-global state, only Linux path is implemented, and correctness depends on the exact jitdump binary format and marker mapping semantics expected by `perf`.
