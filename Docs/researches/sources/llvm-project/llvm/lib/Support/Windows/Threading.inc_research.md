# Research: sources/llvm-project/llvm/lib/Support/Windows/Threading.inc

Source group: `group-006393-bcf7dc2a69c6`
Grouped report: `Docs/researches/groups/group-006393-bcf7dc2a69c6_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/Threading.inc`
- Purpose: Win32 backend for LLVM threading helpers and thread-pool placement/affinity logic.
- Important symbols/configuration: `llvm_execute_on_thread_impl`, `llvm_thread_join_impl`, `set_thread_name`, `set_thread_priority`, `ProcessorGroup`, `getProcessorGroups`, `ThreadPoolStrategy::compute_cpu_socket`, `apply_thread_strategy`, `get_thread_affinity_mask`.
- Dependencies: `_beginthreadex`, `WaitForSingleObject`, `GetLogicalProcessorInformationEx`, processor groups/affinity APIs, `loadSystemModuleSecure`, `RunningWindows11OrGreater`, LLVM `ThreadPriority`, `BitVector`, `Twine`, `SmallString`.
- Integration role: provides the platform implementation for higher-level LLVM thread abstractions and scheduler heuristics, especially on multi-socket / multi-group Windows systems.
- Risks: processor-group logic assumes fairly regular topology, including equal threads-per-socket in `compute_cpu_socket`; affinity-mask handling has a Windows 11 bug workaround; `get_thread_name` intentionally returns empty because Windows thread names are debugger-side metadata only.
- Study notes: background priority uses both `SetThreadPriority` and, when available, `SetThreadInformation` with EcoQoS; MSVC thread naming uses the legacy debugger exception `0x406D1388`.
