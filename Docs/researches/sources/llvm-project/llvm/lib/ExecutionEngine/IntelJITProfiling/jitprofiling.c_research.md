# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/jitprofiling.c

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/jitprofiling.c`
- Purpose: C implementation of Intel’s legacy JIT profiling API loader/shim, dynamically loading the external profiling agent and forwarding events.
- Important symbols: `iJIT_NotifyEvent`, `iJIT_RegisterCallbackEx`, `iJIT_IsProfilingActive`, `FinalizeThread`, `FinalizeProcess`, `iJIT_GetNewMethodID`, `loadiJIT_Funcs`, TLS-backed `ThreadStack`.
- Dependencies/configuration: uses `ittnotify_config.h`, `jitprofiling.h`, platform-specific dynamic loading (`LoadLibrary`/`dlopen`), env vars `INTEL_JIT_PROFILER32/64` and legacy `VS_PROFILER`, plus Android fallback path.
- Integration role: runtime bridge between LLVM’s VTune listener and the external Intel profiling agent. It also emulates call-graph stack IDs per thread for enter/leave notifications.
- Risks: global mutable state (`m_libHandle`, TLS key, `methodID`, `executionMode`) and legacy error handling are fragile; method IDs below 1000 are reserved; `exit(1)` on unexpected thread-exit ordering is harsh; platform-specific loading behavior is dated and environment-driven.
- Study notes: this is vendored legacy compatibility code, not idiomatic LLVM infrastructure. The key behavior is lazy DLL/SO loading plus per-thread virtual stack maintenance for callgraph profiling.
