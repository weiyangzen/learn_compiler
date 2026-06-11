# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/SelfExecutorProcessControl.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/SelfExecutorProcessControl.cpp`
Purpose: executor-process-control implementation for in-process JITs, exposing host execution, wrapper dispatch, default memory/dylib/memory-access services, and bootstrap symbols. Important pieces are `Create`, `runAsMain` / `runAsVoidFunction` / `runAsIntFunction`, `callWrapperAsync`, `jitDispatchViaWrapperFunctionManager`, and nested `InProcessDylibManager`; ctor seeds `JDI` and default bootstrap values. Dependencies include ORC EPC abstractions, host bootstrap helpers, `sys::DynamicLibrary`, `sys::Process`, target triple detection, and optional Apple unwind bootstrap. Risks/study notes: symbol lookup strips Mach-O leading `_`, async wrapper dispatch blocks on a `std::future`, and default services assume same-process trust and address-space access.
