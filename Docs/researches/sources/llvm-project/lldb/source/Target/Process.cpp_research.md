# Research: sources/llvm-project/lldb/source/Target/Process.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a5a86945f3d_0001: lines 1-7080
- chunk_0c39a3ff04af_0002: lines 7081-7226

## Synthesized Findings

### chunk_6a5a86945f3d_0001 lines 1-7080

# Chunk Research: chunk_6a5a86945f3d_0001

Source path: `sources/llvm-project/lldb/source/Target/Process.cpp`
Line range: 1-7080

## Scope

This chunk covers almost all of LLDB's generic `lldb_private::Process` implementation through the start of core-file memory range selection. It includes process settings, plugin selection, process lifecycle, public/private state propagation, stop-event handling, thread-list synchronization, breakpoint-site management, memory read/write helpers, launch/attach/connect/detach/destroy flows, the private state thread, process stdio handling, expression/thread-plan execution, structured-data routing, memory tagging wrappers, and the beginning of `SaveCoreOptions` helper logic. The file continues past this chunk, so final core-save range calculation and tail accessors are unresolved here.

## APIs And Entry Points

- Settings/property APIs are implemented by `ProcessOptionValueProperties`, `ProcessExperimentalProperties`, and `ProcessProperties`. They expose process settings such as memory cache behavior, Python OS plugin path, dynamic-value/expression controls, shared-library stop policy, detach behavior, stop-on-exec, delayed breakpoints, utility expression and interrupt timeouts, OS plugin thread reporting, follow-fork mode, and memory-cache change tracking.
- `Process::FindPlugin` locates a process plugin through `PluginManager`, checks `CanDebug`, and assigns a monotonically increasing process unique id.
- Constructors initialize the process as a `Broadcaster`, configure event names, private-state broadcasters/listeners, run-lock state holders, thread lists, queues, stdio communications, memory caches, delayed runtime/plugin state, and target/platform-derived cache line size. `Finalize` and the destructor tear down dynamic/runtime/plugin state, thread lists, queues, memory caches, notifications, and event queues.
- Event APIs include `GetNextEvent`, `WaitForProcessToStop`, `HandleProcessStateChangedEvent`, `HijackProcessEvents`, `RestoreProcessEvents`, `GetStateChangedEvents`, `PeekAtStateChangedEvents`, `GetStateChangedEventsPrivate`, and `GetEventsPrivate`.
- Lifecycle APIs include `Launch`, `LaunchPrivate`, `LoadCore`, `Attach`, `CompleteAttach`, `ConnectRemote`, `Resume`, `ResumeSynchronous`, `PrivateResume`, `Halt`, `StopForDestroyOrDetach`, `Detach`, `Destroy`, `DestroyImpl`, and `Signal`.
- Thread/queue APIs include `UpdateThreadListIfNeeded`, `UpdateThreadList`, `FindThreadPlans`, `PruneThreadPlans*`, `DumpThreadPlans*`, `UpdateQueueListIfNeeded`, `CreateOSPluginThread`, index-id assignment, `GetThreadStatus`, and `Flush`.
- Breakpoint-site APIs include delayed breakpoint queuing/flushing, create/remove breakpoint sites, enable/disable software breakpoints, breakpoint opcode elision from reads, and wrappers by site id.
- Memory APIs include cached and uncached reads, range reads, memory search, C string and integer/pointer reads, memory writes with software-breakpoint preservation, scalar/object writes, allocation/deallocation, JIT capability probing, memory-region enumeration, memory tagging wrappers, and module loading from memory.
- Runtime/plugin APIs include lazy loading of ABI, dynamic loader, JIT loaders, system runtime, OS plugin, language runtimes, instrumentation runtimes, memory history, structured-data plugins, load-image utility functions, and tracing support stubs.
- Expression execution is centered on `Process::RunThreadPlan`, with helper types/functions `RestorePlanState`, `GetOneThreadExpressionTimeout`, `GetExpressionTimeout`, and `HandleStoppedEvent`. `CallVoidArgVoidPtrReturn` builds a `ThreadPlanCallFunction` and runs it through this machinery.

## Control Flow

- Process creation flows from constructors through listener setup and target/platform defaults. Plugin creation flows through `FindPlugin`, which either honors an explicit plugin name or scans registered process plugins.
- Public waiting (`WaitForProcessToStop`) consumes process events, delegates rendering and selected-thread updates to `HandleProcessStateChangedEvent`, and returns only for terminal or non-restarted stopped states. Stopped/crashed/suspended events choose a selected thread by preferring stop infos that should select, with plan-complete stops preferred.
- Private state changes are set via `SetPrivateState`, which updates private run-lock state, bumps stop ids on stops, clears memory cache, records natural stop events when appropriate, and broadcasts private state events. `ProcessEventData::DoOnRemoval` later updates public state, runs `WillPublicStop`, stop actions, and target stop hooks.
- `ShouldBroadcastEvent` is the main state-filtering gate. It handles stdio teardown for terminal states, coalesces duplicate running events, asks thread lists whether runs/stops should report, refreshes state after stops, marks restarted events, and may call `PrivateResume` to auto-continue.
- The private state thread (`RunPrivateStateThread`) multiplexes control events and private process events. Interrupts during attach are forwarded to `HaltPrivate`; interrupts while running cause `HaltPrivate` and mark the next stopped event as interrupted. Valid private state events are passed into `HandlePrivateEvent`, which decides whether to broadcast externally and manages process IO handler push/pop.
- Launch/attach/connect flows all reset ABI/dynamic-loader/JIT/system-runtime/OS state and target loaded sections before calling plugin virtuals. Successful launch waits for an initial private stop, calls `DidLaunch`, initializes loader/runtime plugins, loads OS plugin if needed, and updates signal filtering. Attach uses `AttachCompletionHandler` as a `NextEventAction` to suppress attach stops, handle expected exec counts, and call `CompleteAttach`.
- Resume takes the public run lock, then `PrivateResume` runs automatic signal filtering, clears stale crash info for natural resumes, calls `WillResume`, asks `ThreadList::WillResume` for direction, runs pre-resume callbacks, bumps resume id, flushes delayed breakpoints, calls `DoResume`, then `DidResume` and `ThreadList::DidResume`.
- Detach/destroy may halt first, discard thread plans, disable/flushed breakpoint sites, call plugin virtuals, stop private state thread, disconnect stdio, cancel process input reader, rebroadcast consumed exit events, and force the public run lock to stopped.
- `RunThreadPlan` serializes expression execution with `m_run_thread_plan_lock`, validates plan/process/thread context, temporarily changes plan visibility/control flags, queues the plan, hijacks process events, resumes and waits for running/stopped events, handles one-thread timeout fallback to all-threads execution, handles fork/vfork/vforkdone stops, halts on timeout or interrupt, optionally starts an override private state thread if invoked on the private state thread, restores selected thread/frame/context, unwinds/discards plans according to options, and rebroadcasts terminal events such as process exit.
- Memory reads are ABI-fixed, optionally served by `m_memory_cache`, and have software breakpoint opcodes replaced with saved original bytes. Writes flush the cache, bump memory ids when needed, and split writes around software breakpoints so overlapping bytes update saved opcode buffers rather than overwriting traps in inferior memory.

## State And Data

- Core process state is split across public/private state in `m_current_private_state_thread_sp`, run locks, `m_last_broadcast_state`, `m_force_next_event_delivery`, `m_resume_requested`, `m_interrupt_tid`, `m_finalizing`, `m_destructing`, and `m_destroy_in_process`.
- Target/process identity uses `m_target_wp`, `m_pid` from the class hierarchy, `m_process_unique_id`, exit status/string guarded by `m_exit_status_mutex`, and telemetry dispatch in `SetExitStatus`.
- Thread state is held in `m_thread_list_real`, user-visible `m_thread_list`, `m_thread_plans`, `m_extended_thread_list`, thread index-id map/counter, queue list/stop id, and stop/resume counters in `m_mod_id`.
- Runtime/plugin state includes `m_abi_sp`, `m_os_up`, `m_system_runtime_up`, `m_dyld_up`, `m_jit_loaders_up`, `m_language_runtimes` guarded by `m_language_runtimes_mutex`, `m_instrumentation_runtimes`, `m_dynamic_checkers_up`, `m_structured_data_plugin_map`, and load-image utility function once-state.
- Breakpoint state includes `m_breakpoint_site_list`, delayed breakpoint map guarded by `m_delayed_breakpoints_mutex`, and breakpoint-site physical state (`m_enabled`, saved opcode bytes, trap bytes, software/hardware type).
- Memory state includes `m_memory_cache`, `m_allocated_memory_cache`, `m_can_jit`, address masks for code/data/highmem, resolved indirect-function address cache, invalid memory ranges, image tokens, and optional architecture-provided memory tag manager.
- IO and async data state includes `m_stdio_communication`, `m_stdio_communication_mutex`, `m_process_input_reader` guarded by `m_process_input_reader_mutex`, `m_stdout_data`, `m_stderr_data`, `m_profile_data` guarded by `m_profile_data_comm_mutex`, and `m_iohandler_sync`.
- `ProcessEventData` stores a weak process reference, event state, restarted/interrupted flags, restart reasons, and an update-state counter that distinguishes private removal, primary public listener removal, and later pending-listener forwarding.

## Dependencies

- The implementation is tightly integrated with LLDB core classes: `Target`, `Debugger`, `Listener`, `Broadcaster`, `Event`, `Thread`, `ThreadList`, `ThreadPlan`, `ThreadPlanCallFunction`, `ThreadPlanBase`, `StopInfo`, `StackFrame`, `RegisterContext`, `Module`, `ObjectFile`, `Platform`, `OperatingSystem`, `DynamicLoader`, `JITLoaderList`, `SystemRuntime`, `LanguageRuntime`, `InstrumentationRuntime`, `MemoryHistory`, `StructuredDataPlugin`, and `UnixSignals`.
- It delegates target-specific work to virtual/plugin hooks such as `DoLaunch`, `DoAttachToProcessWithID`, `DoAttachToProcessWithName`, `DoConnectRemote`, `DoLoadCore`, `DoResume`, `DoHalt`, `DoDetach`, `DoDestroy`, `DoReadMemory`, `DoWriteMemory`, `DoGetMemoryRegionInfo`, `DoReadMemoryTags`, `DoWriteMemoryTags`, `DoWill*`, `Did*`, `Will*`, and `RefreshStateAfterStop`.
- It uses LLVM support for atomics, `StringRef`, `Expected`/errors, `ScopeExit`, `call_once`, logging, time formatting, alignment, and container/range helpers.
- Host dependencies include `Host`, `ThreadLauncher`, `Terminal`, `Pipe`, `ConnectionFileDescriptor`, `SelectHelper`, filesystem/platform installation, and process discovery via `Platform`.
- Expression and utility-call paths depend on scratch type systems, `CompilerType`, `EvaluateExpressionOptions`, `DiagnosticManager`, `UtilityFunction`, and target language/type-system plugins.

## Risks And Edge Cases

- Event ordering is delicate. Public and private states can diverge, hijacked listeners can delay public run-lock transitions, and `DoOnRemoval` intentionally mutates state only at specific event-removal phases.
- Run-lock correctness depends on every early lifecycle path restoring stopped state. Several detach/destroy/halt paths explicitly unlock the public run lock to avoid stranded writer locks after interrupted teardown.
- `RunThreadPlan` has many early-break paths rather than direct returns because cleanup must restore private-state-thread overrides, plan state, selected thread/frame, and rebroadcast terminal events. Pending events on the hijack listener are treated as setup errors.
- `RunThreadPlan` timeout logic has tricky retry behavior: first one-thread timeout may switch to all threads, halt races can receive restarted stop events, and vfork stop-on-fork is deferred until vforkdone to avoid leaving software breakpoints disabled while parent/child share address space.
- Breakpoint correctness depends on delayed breakpoint cache semantics. Logical enabled state can differ from physical inferior state until flushing; writes overlapping software breakpoints must update saved opcode bytes rather than inferior trap bytes.
- Memory APIs frequently ABI-fix addresses. Incorrect ABI or address-mask handling would affect reads, writes, memory-region traversal, indirect-function resolution, and tag operations.
- `ReadMemoryRanges` documents a FIXME: `ReadMemoryFromInferior` promises zero on errors but may not, so callers manually zero failed ranges after checking `Status`.
- `ReadCStringFromMemory(char*)` uses `strlen` on a buffer filled by inferior memory reads after pre-zeroing the destination; behavior relies on zero initialization and bounded cache-line reads.
- `CanJIT` calls `DeallocateMemory` even after failed allocation, passing the returned invalid/failed address; this relies on allocated-memory-cache behavior to safely reject it.
- `SaveOffRegionsWithStackPointers` calls `process.GetABI()->GetRedZoneSize()` without a null check in this visible chunk, so callers likely assume ABI availability before core-save range calculation.
- Structured-data plugin mapping stores `StringRef` keys derived from supported type strings; this is safe only if insertion into `std::map<std::string-like?>` owns/copies as declared in the header. The exact map key type is outside this chunk.

## Unresolved Cross-Chunk References

- The chunk ends while implementing core-file save range helpers. `GetCoreFileSaveRangesStackOnly`, `GetUserSpecifiedCoreFileSaveRanges`, `Process::CalculateCoreFileSaveRanges`, `Process::CalculateCoreFileThreadList`, and `Process::SetAddressableBitMasks` start or finish after line 7080 and must be covered by the next chunk.
- Many key `Process` virtual hooks are declared in headers and implemented by platform/plugin subclasses outside this file: launch/attach/resume/halt/detach/destroy, memory access, memory tags, core loading/saving, signal behavior, structured-data configuration, and memory-region discovery.
- `ProcessEventData` field declarations and helper methods such as `SetRestarted`, `SetInterrupted`, `SetUpdateStateOnRemoval`, and restart-reason storage are in `lldb/Target/Process.h`.
- `DelayedBreakpointCache::RemoveSite`, `ShouldUseDelayedBreakpoints`, `SetBreakpointSiteEnabled`, `UpdateBreakpointSites` declarations, and `BreakpointSiteToActionMap` typing are defined in the class/header context outside the visible implementation.
- `UtilityFunctionScope`, `ProcessEventHijacker`, run-lock helpers, `SetPublicRunLockToRunning/Stopped`, `SetPrivateRunLockToRunning/Stopped`, `ForceNextEventDelivery`, `PrivateStateThread` internals, and stop/resume mod-id types are referenced here but defined in headers or other chunks.
- The generated property enums and defaults come from `TargetProperties.inc` and `TargetPropertiesEnum.inc`, so exact property metadata is not visible in this source chunk.


### chunk_0c39a3ff04af_0002 lines 7081-7226

# Chunk Research: chunk_0c39a3ff04af_0002

Source path: `sources/llvm-project/lldb/source/Target/Process.cpp`
Line range: 7081-7226

## Scope

This chunk closes the helper sequence for LLDB process core-file memory range selection, then defines two `Process` member helpers:

- `Process::CalculateCoreFileSaveRanges(const SaveCoreOptions &, CoreFileMemoryRanges &)`
- `Process::CalculateCoreFileThreadList(const SaveCoreOptions &)`
- `Process::SetAddressableBitMasks(AddressableBits)`

The visible logic is part of the `Process::SaveCore(...)` support path declared in `lldb/Target/Process.h`, but this chunk does not perform core-file writing itself.

## APIs And Responsibilities

`GetCoreFileSaveRangesStackOnly(Process &, const MemoryRegionInfos &, CoreFileMemoryRanges &, std::set<addr_t> &)`: static file-local helper that appends stack memory regions not already represented by stack-pointer-derived ranges. It checks each `MemoryRegionInfo` for `IsStackMemory() == eLazyBoolYes` and skips regions whose end address is already present in `stack_ends`. It calls the cross-chunk `AddRegion` helper with `try_dirty_pages = true`, so stack-only style prefers dirty-page subranges when region metadata supports them.

`Intersect(const MemoryRegionInfo &, const MemoryRegionInfo::RangeType &)`: static file-local helper that creates a new `MemoryRegionInfo` preserving LLDB permissions from the left-hand region while replacing its range with the intersection of the region range and a user-specified `RangeType`. The nearby TODO notes a type-design mismatch: `CoreFileMemoryRanges` is not yet using the same LLDB range abstraction, so intersection is handled through this adapter.

`GetUserSpecifiedCoreFileSaveRanges(Process &, const MemoryRegionInfos &, const SaveCoreOptions &, CoreFileMemoryRanges &)`: static file-local helper that reads `options.GetCoreFileMemoryRanges()`, returns immediately if empty, then intersects user-requested ranges with actual process memory regions. For each process region with an intersecting option entry, it adds either the direct region or an intersected region, always with dirty-page preference enabled.

`Process::CalculateCoreFileSaveRanges(...)`: public helper for core-save plugins. It fetches process memory regions via `GetMemoryRegions`, validates that regions exist and that the save style is not `eSaveCoreUnspecified`, layers user-specified ranges, stack-pointer ranges, dynamic-loader ranges, and style-specific ranges into `ranges`, then validates/finalizes the result with `CoreFileMemoryRanges::FinalizeCoreFileSaveRanges()`.

`Process::CalculateCoreFileThreadList(...)`: filters the process visible thread list (`m_thread_list.Threads()`) through `SaveCoreOptions::ShouldThreadBeSaved(tid)` and returns the selected `ThreadSP` vector. Because `ShouldThreadBeSaved` returns true when no explicit thread set exists, this function returns all visible threads by default.

`Process::SetAddressableBitMasks(AddressableBits)`: converts low-memory and high-memory addressable-bit counts into LLDB address masks with `AddressableBits::AddressableBitToMask`. Nonzero low-memory bits update both code and data masks; nonzero high-memory bits update both highmem code and highmem data masks. If both counts are zero, the function leaves existing masks unchanged.

## Control Flow

Core range calculation proceeds as follows:

1. Query all memory regions into a local `MemoryRegionInfos regions`.
2. Read `SaveCoreStyle core_style = options.GetStyle()`.
3. Fail fast if region query fails, if no regions are returned, or if the style remains `eSaveCoreUnspecified`.
4. Always add user-specified memory ranges first, if any were supplied.
5. Initialize `stack_ends` to track stack regions already saved or intentionally excluded.
6. Unless the style is fully custom with no specified threads, save stack-pointer-derived ranges and dynamic-loader ranges. For `eSaveCoreCustomOnly` with specified threads, this still records selected thread stacks and dynamic loader sections.
7. Dispatch by style:
   - `eSaveCoreCustomOnly`: no additional region sweep.
   - `eSaveCoreFull`: add all readable regions not already represented by stack ends.
   - `eSaveCoreDirtyOnly`: add dirty pages from non-stack-end regions, or fall back to writable regions if no dirty-page metadata is available.
   - `eSaveCoreStackOnly`: add stack-classified regions not already represented by stack ends.
8. Return an error if no ranges were collected.
9. Finalize ranges, which sorts and merges compatible overlaps and can reject incompatible overlapping permissions.

The extra `if (err.Fail())` after the switch is effectively redundant in this visible code because `err` is not reassigned after the initial `GetMemoryRegions` check.

## State And Data Mutations

`CoreFileMemoryRanges &ranges` is an output accumulator mutated by `Append` calls in helpers defined earlier in the file and by helpers in this chunk. The function does not clear it before use, so callers are responsible for passing a fresh or intentionally pre-populated collection. Finalization may sort, merge, and erase entries.

`std::set<addr_t> stack_ends` is local to `CalculateCoreFileSaveRanges`. Earlier helpers populate it with the end addresses of stack-pointer-derived regions. This chunk uses it to avoid re-adding whole stack memory regions that have already been represented by tighter stack ranges.

`CalculateCoreFileThreadList` reads `m_thread_list`, the process thread list potentially mediated by OS plugins, and does not mutate thread state.

`SetAddressableBitMasks` mutates process address mask state through `SetCodeAddressMask`, `SetDataAddressMask`, `SetHighmemCodeAddressMask`, and `SetHighmemDataAddressMask`. The backing fields and user-settings fallback behavior are defined earlier in `Process.cpp` and in `Process.h`.

## Dependencies

Visible dependencies include:

- `lldb_private::Process` memory APIs: `GetMemoryRegions`, `GetMemoryRegionInfo`, `GetDynamicLoader`, `GetThreadList`, and address-mask setters.
- `SaveCoreOptions`: provides save style, explicit memory ranges, explicit-thread detection, and per-thread inclusion policy.
- `MemoryRegionInfo` and `MemoryRegionInfos`: provide ranges, permissions, dirty-page metadata, page size, stack classification, and writable/readable predicates.
- `CoreFileMemoryRanges`: stores `CoreFileMemoryRange` entries and finalizes/validates overlaps.
- `RangeVector`/`RangeDataVector` behavior: `FindEntryThatIntersects`, `Append`, `Sort`, merge and erase behavior indirectly constrain correctness.
- `DynamicLoader::CalculateDynamicSaveCoreRanges`, used before this chunk, supplies TLS/dynamic-loader ranges that this chunk includes through the main calculation path.
- `ThreadList`, `ThreadSP`, and `Thread::GetID`, used to produce the saved thread list.
- `AddressableBits`, used to translate metadata from object files, remote stubs, or core notes into process address masks.

## Risks And Edge Cases

Only one user-specified range entry is considered per process memory region via `FindEntryThatIntersects`. If multiple disjoint user-requested ranges intersect the same process region, this chunk does not visibly iterate over all intersections.

The `Intersect` helper preserves permissions but not other `MemoryRegionInfo` attributes such as dirty-page list, page size, stack classification, name, or backing metadata. Because `AddRegion(..., true, ...)` may try dirty pages, intersected custom ranges might lose dirty-page optimization unless those attributes survive default construction elsewhere.

`GetUserSpecifiedCoreFileSaveRanges` includes a `Process &process` parameter but does not use it in this chunk. This may be legacy shape or symmetry with other helpers.

`stack_ends` de-duplication uses only region end addresses. This is a compact heuristic that works with the stack-pointer range construction earlier, but two unrelated regions sharing an end address would be treated as already represented.

For `eSaveCoreCustomOnly` without specified threads, stack-pointer and dynamic-loader discovery is skipped entirely. User-specified memory ranges are still considered. This is intentional per the comment, but it means TLS/dynamic-loader sections are not automatically included in a purely custom memory-only dump.

If user-specified ranges plus automatic stack/dynamic/style ranges overlap with different permissions, finalization can fail. That failure is deferred until all ranges have been appended.

`CalculateCoreFileThreadList` assumes thread pointers yielded by `m_thread_list.Threads()` are valid; unlike the stack helper in the previous chunk, it does not null-check before dereferencing.

`SetAddressableBitMasks` ignores zero values rather than clearing masks. Passing `{0, 0}` or a zero in one half means "no update" for that half, not "remove mask".

## Unresolved Cross-Chunk References

The behavior of `AddRegion`, `AddDirtyPages`, `SaveOffRegionsWithStackPointers`, `SaveDynamicLoaderSections`, `GetCoreFileSaveRangesFull`, and `GetCoreFileSaveRangesDirtyOnly` is defined immediately before this chunk and is required to understand exact memory-range composition.

The caller path from `Process::SaveCore(...)`, plugin-specific core writers, and `SaveCoreOptions::GetMemoryRegionsToSave()` are outside this chunk; they determine whether `ranges` is fresh, whether option validation has already run, and how finalized ranges are consumed.

The exact semantics of `RangeVector::FindEntryThatIntersects`, `RangeType::Intersect`, and `RangeDataVector::Append` are external utility behavior and determine how partial and duplicate ranges are represented before finalization.

The address-mask setter implementations and mask lookup functions earlier in `Process.cpp` determine how `SetAddressableBitMasks` interacts with process properties such as virtual/highmem addressable bits.

