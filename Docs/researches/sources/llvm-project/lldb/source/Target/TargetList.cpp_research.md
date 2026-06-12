# Research: sources/llvm-project/lldb/source/Target/TargetList.cpp

## Purpose

`TargetList.cpp` implements `lldb_private::TargetList`, the debugger-owned container responsible for creating targets, selecting the active target, tracking targets that are mid-creation, finding targets by executable/process/ID, deleting targets, and broadcasting or forwarding interrupt/signal operations across processes.

## Important APIs/Data Structures

- `TargetList` derives from `Broadcaster`, uses the static broadcaster class name `lldb.targetList`, and stores targets in `m_target_list` protected by `m_target_list_mutex`.
- `m_selected_target_idx` tracks the selected target by index, with out-of-range values normalized back to zero when queried.
- `m_in_process_target_list` tracks newly constructed targets before they are inserted into the public list, allowing module-containment queries during creation and asserting proper registration/unregistration.
- Public creation overloads accept either a triple string plus `OptionGroupPlatform` or a resolved `ArchSpec` plus `PlatformSP`; both delegate to `CreateTargetInternal` and then add/select the target on success.
- Lookup APIs include `FindTargetWithExecutableAndArchitecture`, `FindTargetWithProcessID`, `FindTargetWithProcess`, `FindTargetByGloballyUniqueID`, and `GetTargetSP`.
- Management APIs include `DeleteTarget`, `AddTargetInternal`, `SetSelectedTarget`, `GetSelectedTarget`, `GetNumTargets`, `GetTargetAtIndex`, and `GetIndexOfTarget`.
- Process-wide control helpers include `SendAsyncInterrupt` and `SignalIfRunning`.

## Control Flow

Target creation begins with platform and architecture selection. The triple-string overload validates the requested triple, starts from the debugger's selected platform, applies explicit platform options when present, examines executable module specifications when a file was supplied, and uses module architecture data to refine or disambiguate platform selection. For fat binaries without an explicit architecture, it asks the platform list whether a single platform supports all architectures; multiple candidates produce an error asking the user to specify an architecture.

The ArchSpec overload verifies or creates a compatible platform, falls back to the selected platform, resolves `~` paths and relative paths, detects bundle directories, and asks the platform to resolve the executable. If a module is found, it constructs a non-dummy `Target`, registers it as in-process, installs the executable module with the requested dependent-file policy, optionally records the resolved bundle executable path, and preloads symbols if target settings request it. If no file was supplied, it creates an empty target with the selected architecture/platform. The new target's argv0 and executable search path are then initialized, and the target is primed from the debugger's dummy target before returning.

The public `CreateTarget` wrappers add a successfully created target to the list and select it. `AddTargetInternal` asserts that the target is not already public, unregisters it from the in-process set, appends it, and optionally updates selection. Deletion removes the target shared pointer from `m_target_list` under the recursive mutex.

Lookup methods all take the list mutex and scan the vector for a matching executable/module architecture, process ID, process pointer, globally unique target ID, or raw target pointer. Selection by pointer accepts only valid targets, searches for the pointer in the list, and stores its index; selection by index clamps invalid indexes to zero.

Interrupt and signal helpers either target a specific process by PID or fan out. `SendAsyncInterrupt` calls `Process::SendAsyncInterrupt` for a matching PID, or broadcasts `Process::eBroadcastBitInterrupt` on the target-list broadcaster when no PID is supplied. `SignalIfRunning` sends a signal to all alive processes or to a specific alive process.

## Dependencies

This file depends on LLDB core and target classes including `Debugger`, `Module`, `ModuleSpec`, `Platform`, `Process`, `ObjectFile`, `CommandInterpreter`, and platform option parsing. Utility dependencies include `FileSpec`, `FileSystem`, `Status`, `StreamString`, `Broadcaster`, `Event`, `State`, `Timer`, and `TildeExpressionResolver`. LLVM dependencies include `SmallString`, filesystem helpers, and ADT algorithms.

## Integration Points

`TargetList` is owned by `Debugger` and is the main factory used by command objects and SB API wrappers to create targets. It integrates with `PlatformList` for selected-platform state, platform creation from options, architecture compatibility, and platform disambiguation. It integrates with `ObjectFile::GetModuleSpecifications` to inspect executable architectures before a target exists, and with `Platform::ResolveExecutable` to produce the executable module used by `Target::SetExecutableModule`.

Targets created here are registered in the in-process set before module setup and removed from that set when they enter the public list. This bridges target creation with `AnyTargetContainsModule`, which checks both public and in-process targets. Created targets also inherit dummy-target breakpoints, hooks, scripted overrides, frame recognizers, and signal settings through `PrimeFromDummyTarget`.

Process control integration is deliberately shallow: target list lookup finds the owning target, then delegates interrupts and signals to the process. Target selection integrates with debugger commands by exposing index-based and pointer-based selected-target state.

## Risks

Architecture and platform inference is user-visible and easy to regress. The code distinguishes an explicitly requested triple from an architecture inferred from a single-arch executable, handles incomplete OS/vendor triples, fat-binary ambiguity, and compatibility with the selected platform. Changing this order can select the wrong platform or produce poor diagnostics.

Executable path handling mixes native path resolution, PATH-style executable lookup, bundle resolution, tilde expansion without symlink resolution, relative-path conversion, and platform resolution. Reordering these steps can break local, remote, bundle, or shell-style target creation.

The in-process target registration contract is enforced with assertions. Failing to unregister on successful insertion, or failing to register before module setup, can make module ownership checks incomplete or leave stale entries in `m_in_process_target_list`.

Selection by pointer currently assumes the pointer exists in the public list once validity is checked; if a caller passes a valid target not in the list, the computed distance can be out of range and later normalize to zero. Callers rely on the target-list contract to avoid that path.

Locking uses one recursive mutex for both public targets and in-process targets. Future callbacks from inside locked regions should be checked carefully to avoid re-entrant surprises or long lock holds while process/plugin code runs.

## Test/Build Signals

Build signals include successful compilation against `TargetList.h`, platform option APIs, module-spec/object-file APIs, and process signaling/interruption methods.

Focused tests should cover `target create` with no file, valid and invalid triples, explicit platform options, single-arch executables, fat binaries with and without explicit architectures, incompatible architecture diagnostics, bundle paths, relative paths, tilde paths, executable search-path initialization, dependent-file loading policies, dummy-target priming, target list add/select/delete, selected target fallback, lookup by executable/architecture, lookup by process ID and pointer, globally unique ID lookup, in-process target module containment during creation, async interrupt broadcast, PID-specific interrupts, and signaling all or one alive process.
