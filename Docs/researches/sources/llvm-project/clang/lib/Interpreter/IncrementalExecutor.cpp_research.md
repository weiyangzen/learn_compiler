# Research: sources/llvm-project/clang/lib/Interpreter/IncrementalExecutor.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/IncrementalExecutor.cpp`
- Purpose: builds and configures the incremental execution engine, including in-process ORC JIT and out-of-process execution transport/setup.
- Important symbols/configuration: `createJITTargetMachineBuilder`, `createDefaultJITBuilder`, `createSharedMemoryManager`, `launchExecutor`, `connectTCPSocket`, `createLLJITBuilder`, `outOfProcessJITBuilder`, `IncrementalExecutorBuilder::create`, and `UpdateOrcRuntimePath`. It supports local fork/exec EPC, TCP EPC on Unix+threads, shared-memory JITLink mapping, debugger support, and Orc runtime path discovery.
- Dependencies: ORC/LLJIT/EPC/JITLink runtime APIs, Clang driver/toolchain, target info, Unix sockets/process APIs, and optional Emscripten `WasmIncrementalExecutor`.
- Integration role: this is the backend execution-factory layer used by `Interpreter` to instantiate the right executor for the target and execution mode.
- Risks/study notes: platform behavior is highly conditional; Windows and no-thread builds lose out-of-process support. Orc runtime discovery contains fallback path heuristics and can fail in relocated or unusual toolchain layouts.
