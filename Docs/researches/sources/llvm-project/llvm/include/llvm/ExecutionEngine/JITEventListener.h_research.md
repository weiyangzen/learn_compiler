# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITEventListener.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITEventListener.h`
- Purpose: callback interface for JIT load/unload notifications, mainly for debuggers and profilers. Important symbols are `JITEventListener`, `notifyObjectLoaded`, `notifyFreeingObject`, and factory methods for GDB / Intel JIT / OProfile / perf listeners.
- Dependencies / integration: consumes `RuntimeDyld::LoadedObjectInfo`, `object::ObjectFile`, and build-time config macros like `LLVM_USE_INTEL_JITEVENTS`. Risks and study notes: most factories are compile-time gated and may return `nullptr`; the interface is intentionally sparse and object-granular rather than function-granular.
