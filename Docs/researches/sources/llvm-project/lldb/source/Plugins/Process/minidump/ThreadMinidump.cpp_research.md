# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/ThreadMinidump.cpp

## Purpose
Implements minidump thread objects and chooses the correct register context implementation for each supported architecture.

## Important APIs/data structures
- `ThreadMinidump` stores raw general-purpose register/context bytes in `m_gpregset_data` and caches `m_thread_reg_ctx_sp`.
- `CreateRegisterContextForFrame` dispatches by `ProcessMinidump::GetArchitecture().GetMachine()`.
- x86 and x86_64 paths convert minidump CONTEXT bytes into POSIX core register buffers and construct `RegisterContextCorePOSIX_x86`.
- ARM and ARM64 paths construct `RegisterContextMinidump_ARM` or `RegisterContextMinidump_ARM64` directly from a `DataExtractor`.

## Control flow
Frame-zero register context creation is lazy and cached. Nonzero frames are delegated to the unwinder when available. Architecture dispatch creates a register-info interface/converter pair for x86-family targets or direct minidump register contexts for ARM-family targets. `CalculateStopInfo` returns false; process-level exception streams handle stop reasons.

## Dependencies
Depends on `ProcessMinidump`, all minidump register-context headers, Linux x86 register interfaces, ELF-core POSIX x86 register context utilities, LLDB `RegisterContext`, `Target`, `Unwind`, and `DataExtractor`.

## Integration points
`ProcessMinidump::DoUpdateThreadList` constructs these threads using normal or exception context bytes. The created register contexts feed LLDB register commands, unwinding, and stack display.

## Risks
Architecture support must match `ProcessMinidump::DoLoadCore`; adding a new architecture requires changes in both places and CMake. The x86 paths allocate `RegisterInfoInterface` with `new` and pass ownership expectations to `RegisterContextCorePOSIX_x86`; incorrect ownership assumptions would leak or double-free. Null converter buffers from malformed contexts must be tolerated by downstream register contexts.

## Test/build signals
Built by the minidump plugin. Tests should create thread contexts for x86, x86_64, ARM, ARM64, WOW64, malformed context bytes, and unwound nonzero frames.
