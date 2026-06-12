# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/ProcessGDBRemote.cpp

## Purpose

`ProcessGDBRemote.cpp` implements LLDB's `ProcessGDBRemote` process plugin, the main adapter between LLDB's generic `Process` abstraction and a GDB remote protocol stub such as `debugserver` or `lldb-server`. It owns connection setup, launch/attach, resume/stop state transitions, thread discovery, stop-reply decoding, memory/register access, breakpoints, watchpoints, module loading, async packets, fork/vfork handling, and the `process plugin packet ...` diagnostic command family.

The file is intentionally broad because it is the orchestration point for remote process control. Lower-level packet transport and capability probing live behind `m_gdb_comm`, while this file translates those packets into LLDB target, process, thread, register, memory, module, and stop-info state.

## Important APIs and Data Structures

- `ProcessGDBRemote`: concrete process plugin registered with `PluginManager`. Key methods include `CreateInstance`, `CanDebug`, `DoConnectRemote`, `DoLaunch`, `DoAttachToProcessWithID`, `DoAttachToProcessWithName`, `DoResume`, `DoHalt`, `DoDetach`, `DoDestroy`, `DoReadMemory`, `DoWriteMemory`, breakpoint/watchpoint methods, module-loading methods, and fork/vfork callbacks.
- `PluginProperties`: wraps process plugin settings generated from `ProcessGDBRemoteProperties.inc`, including packet timeout, target definition file, SVR4 library-list use, `g` packet reading, and packet test delay.
- `m_gdb_comm`: the central `GDBRemoteCommunicationClient`-style communication object. This file relies on it for protocol handshakes, packet sends, feature probing, launch/attach packets, stop replies, memory/register/module queries, trace packets, symbol lookup requests, and remote structured-data configuration.
- `m_async_broadcaster`, `m_async_listener_sp`, `m_async_thread`: implement the internal async control loop. Public resume/attach code broadcasts continue packets; `AsyncThread` sends the packet, waits for the stop reply, and updates private process state.
- Thread caches: `m_thread_ids`, `m_thread_pcs`, `m_jthreadsinfo_sp`, `m_jstopinfo_sp`, and `m_thread_list_real` synchronize remote thread IDs, expedited PCs, JSON stop records, and LLDB `ThreadGDBRemote` instances.
- Register metadata: `m_register_info_sp`, `m_registers_flags_types`, and `m_registers_enum_types` hold dynamic remote register descriptions from Python target definitions, target XML, `qRegisterInfo`, or fallback register tables.
- Stop data structures: `ExpeditedRegisterMap`, `StringExtractorGDBRemote`, `StructuredData::Dictionary`, and stop-reason fields such as signal, reason, description, Mach exception metadata, queue metadata, added binaries, and detailed binary information.
- Memory and flash state: `m_max_memory_size`, `m_remote_stub_max_memory_size`, `m_memory_cache`, `m_addr_to_mmap_size`, `m_allow_flash_writes`, and `m_erased_flash_ranges` control packet chunking, expedited cache fills, inferior `mmap` fallback allocation, and `vFlash*` sequencing.
- Breakpoint/watchpoint state: `BreakpointSite`, `m_watchpoint_resource_list`, `WatchpointResourceSP`, `WatchpointAlgorithms::AtomizeWatchpointRequest`, `GDBStoppointType`, and batched `jMultiBreakpoint` request/response helpers.
- Module state: `LoadedModuleInfoList`, `ModuleSpec`, `m_cached_module_specs`, shared-cache info, and dynamic-loader calls translate remote XML/JSON module reports into LLDB target module load/unload notifications.

## Control flow

Plugin initialization is small: `Initialize` registers the plugin and `DebuggerInitialize` installs settings. `CreateInstance` refuses crash-file based creation and constructs a process for normal remote debugging. The constructor sets async event names, subscribes to continue/exit events, applies packet timeout and `g`-packet settings, and initializes process-local state.

Connection setup starts through `DoConnectRemote`, `DoLaunch`, or attach methods. `ConnectToDebugserver` optionally opens a `ConnectionFileDescriptor`, performs the GDB remote handshake, probes key capabilities (`qHostInfo`, thread suffixes, `vCont`, `vAttachOrWait`, error strings), and sends platform/process startup commands. Local launch paths call `LaunchAndConnectToDebugserver`, locate `debugserver`/`lldb-server`, create a socket pair, launch the stub, bind the socket to `m_gdb_comm`, start the async thread, then complete the same handshake.

Launch configures stdio, ASLR, detach-on-error, architecture, event data, working directory, environment, and argv before sending the launch packet. Attach builds `vAttach`, `vAttachName`, `vAttachWait`, or `vAttachOrWait` packets and broadcasts them to the async thread. After launch/attach, `DidLaunchOrAttach` builds register information, reconciles target architecture with remote host/process architecture, loads stub-known binaries, applies `qOffsets`, maps supported structured-data plugins, and sets Unix signal definitions.

Resume builds the most capable continue packet it can. Forward resume prefers `vCont` when available and falls back to simple `c`, `C`, `s`, or `S` packets for simpler cases. Reverse execution uses `bs` or `bc` and rejects unsupported combinations such as signal delivery in reverse or reverse-stepping multiple threads. The selected packet is sent to `AsyncThread` through `m_async_broadcaster`, and `DoResume` waits for an acknowledgment that the run packet was sent.

`AsyncThread` owns the run-to-stop wait. On a continue event it sets the process running, calls `SendContinuePacketAndWaitForResponse`, clears thread caches, stores the stop packet, sets private state, decodes exit packets, and handles attach failures such as debugserver's SIP-related `E87`. Shutdown is driven by the async thread exit event and `m_gdb_comm.Disconnect`.

Stop handling runs through `SetLastStopPacket`, `RefreshStateAfterStop`, `WillPublicStop`, and `SetThreadStopInfo`. Stop replies in `T`/`S` format are parsed for signal, thread ID, thread list, expedited registers, expedited memory, JSON stop info, queue metadata, watch/break reasons, library changes, fork/vfork info, addressable-bit metadata, and detailed binary records. JSON thread dictionaries are parsed through the parallel `StructuredData` path. Both paths converge on the full `SetThreadStopInfo` overload, which creates/fetches `ThreadGDBRemote`, updates expedited registers and queue metadata, then creates LLDB stop reasons for trace, breakpoint, watchpoint, exception, history boundary, exec, processor trace, fork, vfork, vforkdone, signal, interrupt, or Mach exception.

Register discovery is layered. `BuildDynamicRegisterInfo` first honors a Python target definition, then tries target XML via `qXfer:features:read`, then `qRegisterInfo`, then architecture fallback registers. XML parsing supports `<target>`, includes, groups, features, register flags, enum values, register set names, generic register numbers, value/invalidate register relationships, and architecture hints. `AddRemoteRegisters` normalizes remote register numbers to local register numbers and lets the ABI plugin augment metadata before storing it.

Memory reads use `x` packets if supported, otherwise `m`, and clamp transfer size to the remote packet limit. `ReadMemoryRanges` can use `MultiMemRead` and falls back to generic `Process::ReadMemoryRanges` on unsupported or malformed responses. Memory writes use `M` for RAM and `vFlashErase`/`vFlashWrite`/`vFlashDone` for flash, with erased range tracking. Allocation uses remote allocation packets when available and inferior `mmap`/`munmap` calls otherwise. Memory tag access is delegated to `m_gdb_comm`.

Breakpoint insertion first tries remote software `Z0`, then hardware `Z1`, then local software patching if hardware is not required. Disabling mirrors the chosen site type. `UpdateBreakpointSites` batches breakpoint changes through `jMultiBreakpoint` when supported and falls back to per-site operations otherwise. Watchpoints are atomized into hardware resources using `WatchpointAlgorithms`, installed with GDB stoppoint packets, tracked in `m_watchpoint_resource_list`, and unwound on partial failure.

Module loading uses remote SVR4 XML (`libraries-svr4`) when enabled and supported, older `libraries` XML otherwise, plus JSON helper packets for dynamic libraries, dyld state, shared cache info, and module specs. `LoadModules` reconciles the target image list, unloads missing libraries, identifies an executable module when appropriate, appends new modules, and emits load/unload notifications. `ModulesDidLoad` then services remote symbol lookup requests.

Fork and vfork handling temporarily disables software breakpoints, optionally removes/reinstalls hardware traps, chooses follow-parent or follow-child, detaches the non-followed process, updates the process ID when following the child, and special-cases expression evaluation so follow-child can be overridden to preserve the expression context.

The command objects at the end add `process plugin packet history`, `send`, `monitor`, `xfer-size`, and `speed-test`. They expose packet history, raw packet sending, `qRcmd`, transfer-size tuning, and performance testing for diagnostics.

## Dependencies

This file depends heavily on LLDB core abstractions: `Process`, `Target`, `ThreadList`, `ThreadGDBRemote`, `BreakpointSite`, `Watchpoint`, `WatchpointResource`, `Module`, `ModuleList`, `DynamicLoader`, `ABI`, `Platform`, `Debugger`, `CommandInterpreter`, `StructuredData`, `Status`, `FileSpec`, `StreamString`, `DataBufferHeap`, `MemoryRegionInfo`, `UnixSignals`, and `StopInfo`.

It also depends on the gdb-remote plugin support layer: `ProcessGDBRemote.h`, `GDBRemoteRegisterContext.h`, `GDBRemoteRegisterFallback.h`, `ProcessGDBRemoteLog.h`, `ThreadGDBRemote.h`, `GDBRemoteSignals`, `InferiorCallPOSIX`, `StopInfoMachException`, and `StringExtractorGDBRemote`.

Host and transport dependencies include `ConnectionFileDescriptor`, `Socket::CreatePair`, `SharedSocket`, `Host`, `HostInfo`, `HostThread`, `ThreadLauncher`, `PseudoTerminal`, `FileSystem`, platform-specific POSIX headers, and macOS-specific `sysctl` logic for translated processes.

LLVM utilities provide `StringRef`, `StringSwitch`, `StringMap`, `Expected`, `Error`, `ScopeExit`, `formatv`, `raw_ostream`, `interleave`, `zip_equal`, and XML support through LLDB's `XMLDocument`/`XMLNode` wrapper.

## Integration points

- LLDB plugin system: registered as the gdb-remote process plugin and exposed through global plugin settings.
- LLDB process state machine: implements `Process` virtual behavior for launch, attach, resume, stop refresh, halt, detach, destroy, memory, allocation, breakpoints, watchpoints, module notifications, fork/vfork, exec, trace, core saving, and structured data.
- Remote stubs: speaks GDB remote packets including handshake, `qHostInfo`, `qProcessInfo`, `vCont`, `vAttach*`, `qRegisterInfo`, `qXfer:features:read`, `m`/`M`/`x`, `MultiMemRead`, `Z`/`z`, `jMultiBreakpoint`, `qXfer:libraries*`, JSON `jGet*` packets, trace packets, memory-tag packets, `qSaveCore`, and monitor packets.
- Platform layer: local debugserver discovery/launch, remote-file core retrieval, platform-specific thread creation breakpoints, Unix signal definitions, module lookup, and startup commands.
- Dynamic loader and module system: load-address reconciliation, shared library list parsing, standalone firmware binary loading, shared cache indexing, `ModulesDidLoad` symbol lookup service, and executable-module correction.
- Thread and stop-info model: creates `ThreadGDBRemote` objects, populates expedited registers/memory, updates queue/libdispatch metadata, and maps remote stop reasons onto LLDB `StopInfo`.
- Diagnostic command interpreter: contributes `process plugin packet` subcommands that interact directly with the active `ProcessGDBRemote`.

## Risks

- The file centralizes many protocol behaviors, so small changes can affect launch/attach, resume, stop handling, memory, and module loading simultaneously.
- Async control is timing-sensitive. `DoResume` waits for a run-packet-sent event while `AsyncThread` also drives state transitions and connection loss; changes can introduce resume timeouts, dead async threads, or stale private state.
- Stop reply parsing accepts many optional and legacy packet shapes. Invalid or missing thread IDs, stale `S` packets, malformed JSON, unexpected PID/TID pairs, and remote-specific keys can silently degrade into generic signal stops or invalid state.
- Dynamic register information has several fallbacks and mutates register metadata after stop packets. Incorrect register numbering, XML include handling, flag/enum parsing, ABI augmentation, or reconfiguration can corrupt expedited register values and expression/call behavior.
- Breakpoint behavior depends on remote capability caching. The code deliberately probes support before and after packets, falls back across software/hardware/local methods, and has separate batched and unbatched paths; mismatches can leave sites physically installed or logically marked incorrectly.
- Watchpoint resource management is explicitly incomplete for shared/overlapping resources. Comments note future work around combining or restoring resources, so changes here need extra care around partial failures and multi-watchpoint hardware constraints.
- Flash writes require ordered writes, prior erasure, block alignment, and `vFlashDone`; errors must not leave the remote in flash programming mode.
- Fork/vfork handling assumes available thread IDs such as `m_thread_ids.front()` and makes process-selection changes through remote thread packets. Expression-evaluation overrides add user-visible policy complexity.
- XML and JSON support is optional or remote-dependent. When XML parsing is disabled or remote responses are malformed, the file must fall back cleanly without leaving incomplete architecture/register/module state.
- Some helpers silently ignore invalid data, as noted by local FIXME comments. That improves compatibility but can hide malformed remote data in tests unless logs are checked.

## Test/Build Signals

- Build signals: this file requires the gdb-remote plugin sources, generated `ProcessGDBRemoteProperties.inc` and `ProcessGDBRemotePropertiesEnum.inc`, XML support conditionals, platform socket/process-launch support, and platform-specific headers guarded by `LLDB_ENABLE_POSIX`, `__APPLE__`, or `_WIN32`.
- Core compile-sensitive areas include the many virtual method definitions matching `ProcessGDBRemote.h`, command object construction, structured-data and XML APIs, `llvm::Expected`/`llvm::Error` ownership, and platform-specific `debugserver` path logic.
- Useful behavior tests should cover remote connect handshake, local debugserver launch, launch stdio setup, attach by PID/name/wait, forward and reverse resume packet selection, async exit/lost-connection handling, `T`/`S` stop replies, JSON `jThreadsInfo`/`jstopinfo`, exec stop register rebuild, PID mismatch rejection, breakpoint/watchpoint stop reasons, and signal/interrupt mapping.
- Register tests should exercise Python target definitions, target XML with includes/groups/flags/enums, `qRegisterInfo` fallback, architecture inference from XML, disabled XML builds, and fallback register tables.
- Memory tests should cover `x` versus `m`, transfer-size clamping, malformed and partial `MultiMemRead`, memory tag read/write delegation, flash erase/write/done ordering, remote allocation, and inferior `mmap` fallback.
- Breakpoint tests should include software, hardware-required, remote unsupported fallback, disable by site type, batched `jMultiBreakpoint` success, response count mismatch, per-site errors, and fallback to unbatched operations.
- Module tests should include SVR4 library XML, legacy library XML, `library` stop reply reloads, `qFileLoadAddress`, shared cache info, module-spec caching, executable-module correction, and remote symbol lookup serving after module loads.
- Fork/vfork tests should cover follow-parent, follow-child, expression-evaluation override, keep-stopped detach fallback, hardware trap reinstallation, software breakpoint restoration after vforkdone, and exec while vfork is in progress.
- Diagnostic command tests should cover packet history, raw packet send, monitor `qRcmd`, transfer-size parsing, speed-test options, and profile-data thread-ID harmonization.
