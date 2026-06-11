# Research: sources/llvm-project/llvm/lib/ExecutionEngine/PerfJITEvents/PerfJITEventListener.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/PerfJITEvents/PerfJITEventListener.cpp`
Purpose: implements a `JITEventListener` that emits Linux `jitdump` records so `perf` can attribute samples to JITted functions, including source line mappings.

Important symbols/configuration:
- `PerfJITEventListener` owns process-global jitdump state: `Pid`, `JitPath`, `DumpFd`, `Dumpstream`, `Mutex`, `MarkerAddr`, `SuccessfullyInitialized`, `CodeGeneration`.
- `LLVMPerfJitHeader`, `LLVMPerfJitRecordCodeLoad`, `LLVMPerfJitRecordDebugInfo`, `LLVMPerfJitDebugEntry` mirror the perf jitdump ABI.
- `perf_get_timestamp()` uses `CLOCK_MONOTONIC`; constructor bails out if unsupported.
- `InitDebuggingDir()` honors `JITDUMPDIR`, otherwise writes under `~/.debug/jit/llvm-IR-jit-<date>...`.
- `OpenMarker()` mmaps the dump file with `PROT_EXEC`; this is the perf discovery mechanism.

Dependencies/integration:
- Pulls debug line info from `DWARFContext::create(DebugObj)` and `LoadedObjectInfo::getObjectForDebug`.
- Iterates functions via `computeSymbolSizes(DebugObj)`, `SymbolRef`, and emits debug records before code-load records per jitdump spec.
- Exported through `JITEventListener::createPerfJITEventListener()` and C API `LLVMCreatePerfJITEventListener`.

Risks:
- Linux/procfs/perf specific: relies on `/proc/self/exe`, `mmap`, `clock_gettime`, and perf’s marker semantics.
- `NotifyCode` writes machine code bytes by treating `CodeAddr` as a host pointer; this assumes in-process executable memory.
- `NotifyDebug` adds a hardcoded `0x40` ELF-header adjustment for perf’s reconstructed image; fragile if assumptions change.
- `notifyFreeingObject` is intentionally empty, so unload visibility depends on `munmap` behavior outside this file.

Study notes:
- Good entry point for understanding LLVM’s perf integration contract.
- The mutex is mostly about serialized file writes and tsan-friendly teardown, not higher-level listener lifecycle management.
