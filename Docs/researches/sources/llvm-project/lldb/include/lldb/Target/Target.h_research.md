# Research: sources/llvm-project/lldb/include/lldb/Target/Target.h

## Purpose

`Target.h` defines LLDB's central debug target object and its associated properties, expression options, module management, breakpoint/watchpoint APIs, launch/attach process ownership, hooks, synthetic frame-provider descriptors, tracing, memory reads, and statistics.

## Important APIs and Data Structures

- Target settings are split across `TargetExperimentalProperties` and `TargetProperties`, covering architecture, launch I/O, environment, source/object path maps, symbol loading, expression behavior, display limits, auto-loaded scripts, dummy signals, and utility-expression settings.
- `EvaluateExpressionOptions` collects expression execution policy, language, prefix, timeouts, dynamic-value behavior, breakpoint handling, unwind/trap choices, cancel callbacks, fix-it behavior, REPL mode, utility-expression state, language options, and preferred lookup contexts.
- `Target` derives from `TargetProperties`, `Broadcaster`, `ExecutionContextScope`, and `ModuleList::Notifier`.
- `TargetEventData` packages target, created-target, and module-list data for target broadcaster events.
- Breakpoint/watchpoint APIs create source, regex, function, address, exception, scripted, and generic breakpoints; manage names; serialize/restore; enable/disable/remove; and manage resolver overrides.
- Module and address APIs include `GetOrCreateModule`, `ModulesDidLoad`, `ModulesDidUnload`, `SetExecutableModule`, image access, architecture changes, section load/unload history, load/file address resolution, and target/file/live memory reads.
- Hook APIs include legacy stop hooks (`StopHook`, command/script/code subclasses) and broader lifecycle hooks (`Hook`, command/script subclasses) for module load/unload and process stop events.
- Target-owned state includes the platform, process, image list, scratch type systems, synthetic frame-provider descriptors, REPLs, source manager, stop hooks, hooks, trace object, frame recognizer manager, dummy signals, register type builder, and `TargetStats`.

## Control Flow

Targets are constructed through `TargetList`, then configured with an executable module, architecture, platform, launch settings, breakpoints, hooks, and optional synthetic frame providers. Launch or attach creates a `Process` owned by the target. Module load/unload notifications update image state, section load history, breakpoints, hooks, and broadcasts. Expression evaluation starts from target-level options and delegates to language runtimes, scratch type systems, and function callers. Stop processing can run target hooks and stop hooks, which may request continued execution. Statistics collection serializes the target's state and timing into JSON.

## Dependencies

The header depends on LLDB breakpoint/watchpoint, core address/module/disassembler/structured-data/settings, expression, host launch info, symbol/type-system, execution context, path mapping, section-load history, statistics, synthetic frame providers, thread specs, architecture, broadcaster, realpath, scripted metadata, stream, timeout, public LLDB types, and LLVM `MapVector`/`StringRef`.

## Integration Points

`TargetList` is the factory and owner list. `Debugger` owns selected targets and global settings. `Process` is created, launched, attached, cleaned up, and destroyed through `Target`. Breakpoint, module, dynamic loader, platform, language runtime, expression parser, REPL, trace, frame recognizer, scripted hook, and SB API layers all route major operations through `Target`.

## Risks

`Target` is a large ownership hub, so lock ordering matters; comments call out potential ABBA deadlocks when module preloading runs in parallel with `GetOrCreateModule`. Process lifetime is tightly controlled, and stale `ProcessSP` or invalid target state can leak into SB APIs. Hook auto-continue behavior can unexpectedly resume execution. Synthetic frame-provider descriptors need locking and invalidation across all threads. Target properties are user-visible, so defaults and enum behavior affect command compatibility.

## Test/Build Signals

Build signals include broad LLDB libraries compiling because many headers include `Target.h`. Runtime signals include target creation/deletion, launch/attach, module load/unload broadcasts, breakpoint/watchpoint creation and serialization, expression evaluation with timeouts and language options, hook filtering and auto-continue behavior, synthetic frame-provider invalidation, trace creation, memory reads from live and file-backed sources, and stable `statistics` JSON.
