# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/ThreadMinidump.h

## Purpose
Declares the minidump `Thread` implementation used to expose captured thread contexts from a minidump file.

## Important APIs/data structures
- `ThreadMinidump : Thread` overrides register context access/creation, refresh, and stop-info calculation.
- Stores `m_thread_reg_ctx_sp` and raw `m_gpregset_data` bytes from the dump or exception stream.

## Control flow
Constructed with a minidump thread record and raw context bytes. Register contexts are created lazily for frame zero and cached; nonzero frames are handled by unwinding in the implementation.

## Dependencies
Depends on `MinidumpTypes.h` and LLDB `Thread` APIs. The implementation connects this declaration to `ProcessMinidump` and architecture-specific register contexts.

## Integration points
Created by `ProcessMinidump::DoUpdateThreadList` for each minidump thread. It is the per-thread bridge between minidump context bytes and LLDB register/unwind APIs.

## Risks
The class assumes `m_gpregset_data` remains valid for the life of the parser-backed process. Empty or malformed context bytes can prevent useful register-context creation.

## Test/build signals
Compilation through the minidump plugin. Runtime tests should confirm thread id propagation, lazy register creation, and architecture-specific register reads.
