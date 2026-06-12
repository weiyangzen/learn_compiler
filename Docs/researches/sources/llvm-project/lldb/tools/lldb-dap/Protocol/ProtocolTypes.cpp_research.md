# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolTypes.cpp

## Purpose
This file implements JSON serialization and parsing for DAP data types used across requests, responses, and events, such as sources, capabilities, breakpoints, variables, stack frames, modules, and disassembled instructions.

## Important APIs/Data Structures
- Source and presentation hint conversion.
- Capability feature mapping through `AdapterFeature` and `Capabilities`.
- Completion, checksum, column, breakpoint mode, and stepping-granularity enum mappings.
- Breakpoint-related conversions for source/function/data/instruction breakpoints and breakpoint results.
- Data display conversions for `Variable`, `VariablePresentationHint`, `Scope`, `StackFrame`, `Module`, `Thread`, and `DisassembledInstruction`.
- Exception and compile-unit response types.

## Control Flow
The file follows a repeated pattern: parse enum strings with `StringSwitch`, parse objects with `ObjectMapper`, and serialize only non-default optional fields. Capability serialization iterates the supported feature set and emits boolean feature keys. Disassembled-instruction serialization emits `"-1"` for invalid addresses for VS Code compatibility. Stack frame serialization emits line/column fields only with source objects and falls back to zero locations otherwise.

## Dependencies
The file depends on `ProtocolTypes.h`, `JSONUtils.h`, `ProtocolUtils.h`, LLDB invalid constants/types, LLVM string/JSON utilities, and assertions.

## Integration Points
All protocol request and event bodies use these type serializers. Handlers populate these structures from LLDB state, while protocol transport code relies on this file to produce DAP-compliant JSON.

## Risks
Enum string mappings must remain exactly aligned with DAP names and advertised capabilities. Optional-field omission affects client behavior, especially for variables, memory references, and stack frames. There is a likely typo-risk area in `StepInTarget` serialization where `endColumn` emission is guarded by `endLine` compared to the column sentinel.

## Test/Build Signals
Tests should cover every enum mapping, optional/default field omission, invalid disassembly address serialization, variable memory-reference decoding, stack-frame source and no-source forms, capabilities round trip, and breakpoint serialization. Build coverage requires all protocol data structures to stay synchronized with this implementation.
