# Research: sources/llvm-project/lldb/source/API/SBDebugger.cpp

## Purpose
`SBDebugger.cpp` implements the public debugger object, the top-level SB API entry point for LLDB lifecycle, I/O, commands, targets, platforms, events, settings, type formatting, logging, tracing, and interrupts.

## Important APIs/Data Structures
`SBDebugger` wraps `DebuggerSP m_opaque_sp`. A process-wide `ManagedStatic<SystemLifetimeManager>` controls initialization/termination. APIs cover `Initialize`, `Create`, `Destroy`, I/O file/string setup, command interpreter access, process-event handling, target creation/deletion/selection, platform selection/enumeration, command-interpreter runs, settings/internal variables, terminal/prompt/language options, type categories/formatters, logging callbacks, destroy callbacks, trace loading, and interrupt requests.

## Control Flow
Creation serializes through a static mutex to avoid init-file/global-format races, creates a private debugger, and sources or skips init files. `HandleCommand` executes through `SBCommandInterpreter`, flushes output/error, then drains process events synchronously when async execution is disabled. Target creation routes through `TargetList` with triples, arch specs, or platform options. Event helper APIs decode progress/diagnostic events into structured data.

## Dependencies
This file depends on most high-level LLDB subsystems: `Debugger`, `SystemInitializerFull`, `TargetList`, `PlatformList`, `PluginManager`, `Progress`, `Diagnostics`, `DataVisualization`, `CommandInterpreter`, `Process`, `TypeSystem`, `SBTarget`, `SBPlatform`, `SBCommandInterpreter`, `SBFile`, `SBStructuredData`, `SBTrace`, and LLVM signal/dynamic-library utilities.

## Integration Points
Nearly every public SB workflow begins here: lifecycle initialization, debugger instance creation, command loops, target/process management, platform discovery, type-formatting APIs, logging, telemetry, and trace loading. It also owns user-visible stdio wiring.

## Risks
Global lifecycle and init-file sourcing are concurrency-sensitive. Many methods return default values when the debugger is invalid, so misuse can be silent. I/O ownership must be correct for `FILE`/`SBFile` wrappers. `GetTerminalHeight` currently returns terminal width, a likely behavioral bug. Some deprecated or stubbed APIs return fixed values.

## Test/Build Signals
Coverage should include initialize/terminate idempotence, debugger create/destroy, I/O file/string error paths, command execution with event draining, target and platform APIs, settings JSON, type formatter category operations, logging callbacks, destroy callbacks, interrupts, and trace loading errors. Build signals often surface from private `Debugger`, `TargetList`, or `DataVisualization` API changes.
