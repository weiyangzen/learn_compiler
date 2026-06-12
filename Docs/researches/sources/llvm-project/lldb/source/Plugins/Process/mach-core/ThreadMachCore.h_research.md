# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/ThreadMachCore.h

## Purpose
Declares the thread representation used by the Mach-O core process plugin.

## Important APIs/data structures
- `ThreadMachCore : Thread` overrides state refresh, name access, register-context access/creation, and stop-info calculation.
- Stores `m_thread_name`, `m_dispatch_queue_name`, `m_thread_dispatch_qaddr`, `m_thread_reg_ctx_sp`, and `m_objfile_lc_thread_idx`.
- Provides thread-id validity and simple name/dispatch-queue setters.

## Control flow
`ProcessMachCore` constructs each thread with the object-file LC_THREAD index. Register context creation is lazy; frame zero reads core-file state and unwound frames delegate to the unwinder.

## Dependencies
Depends on LLDB `Thread` and register context/shared pointer types. `ProcessMachCore` is declared as a friend so process code can coordinate thread internals.

## Integration points
Instances populate LLDB's thread list for Mach-O core files. The object-file thread-context index is the bridge from process-level core parsing into per-thread register access.

## Risks
Thread identity is synthetic when metadata is missing, and the LC_THREAD index must remain aligned with object-file context ordering. Queue fields are present but lightly used compared with live process plugins.

## Test/build signals
Compilation through `lldbPluginProcessMachCore` checks declarations. Runtime validation includes thread-list population and register access from Mach core files.
