# Research: sources/llvm-project/lldb/examples/python/templates/scripted_process.py

## Purpose

`scripted_process.py` is the Python template and compatibility layer for LLDB scripted process plugins. It defines abstract process, thread, and frame contracts; a passthrough implementation that mirrors another live `SBProcess`; and architecture register-description tables that scripted threads/frames can return to LLDB.

## Important APIs and Data Structures

- `ScriptedProcess` exposes the process-side plugin API: capabilities, memory-region lookup, thread discovery, memory reads/writes, loaded images, PID, launch/attach/resume behavior, liveness, metadata, breakpoint creation, and scripted thread plugin selection.
- `ScriptedThread` exposes thread identity, state, stop reason, frames, register info, register context bytes, queue, and extended information.
- `ScriptedFrame` exposes frame id, PC, symbol context, inline/artificial/hidden flags, display name, variables, register info, and register context bytes.
- `PassthroughScriptedProcess` and `PassthroughScriptedThread` wrap a debugger target selected by `driving_target_idx`.
- `ARM32_GPR`, `ARM64_GPR`, `HEXAGON_GPR`, and `INTEL64_GPR` are LLDB register dictionaries with names, sizes, offsets, encodings, formats, and generic/DWARF/GCC aliases.

## Control Flow

Construction starts from an `SBExecutionContext`, `SBProcess`, `SBThread`, or `SBStructuredData` argument set. The base classes validate LLDB objects, cache target/architecture state, and leave data-producing methods abstract or defaulted. Register metadata is selected from the target triple architecture.

The passthrough process reads `driving_target_idx`, finds a debugger target, copies live process threads into scripted thread wrappers, and records loaded module paths/load addresses. Memory operations delegate to the driving process. Resume forces the scripted LLDB process through running and optionally stopped states. Passthrough threads map index IDs back to driving threads, synthesize stop reasons, and pack general-purpose register values from frame register sets.

## Dependencies

The file depends on `lldb` Python APIs, `SBExecutionContext`, `SBTarget`, `SBProcess`, `SBThread`, `SBStructuredData`, `SBData`, `SBError`, `SBMemoryRegionInfo`, LLDB state/stop constants, plus standard `json`, `struct`, and `signal`.

## Integration Points

LLDB's scripted process plugin loads these classes by fully qualified Python class name. Subclasses are expected to implement the abstract methods and return register dictionaries/contexts in LLDB's scripted process schema. The passthrough classes integrate with another debugger target and are useful for tests or examples that mirror a real process through the scripted process API.

## Risks

Register-context packing assumes all general-purpose values parse as hex and match table order/width. Architecture selection is string-based and raises on unknown triples. Passthrough stop reasons are incomplete and use architecture-specific approximations. The default PID is synthetic, writes and breakpoints are unsupported unless overridden, and `SBStructuredData` arguments must contain the expected keys.

## Test/Build Signals

Useful signals include LLDB loading the module without Python exceptions, a scripted process appearing with expected threads/images, memory reads/writes matching the driving process, register panes decoding with correct names/offsets, and stop reasons behaving consistently on x86_64 and arm64 passthrough targets. Static checks should cover abstract-method signatures expected by LLDB.
