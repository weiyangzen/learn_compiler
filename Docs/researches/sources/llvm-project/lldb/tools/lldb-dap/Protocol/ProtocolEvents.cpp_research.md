# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolEvents.cpp

## Purpose
This file implements JSON serialization for DAP event body types used by lldb-dap.

## Important APIs/Data Structures
- `CapabilitiesEventBody` serializes changed capabilities.
- `ModuleEventBody::Reason` maps module event reason enums to `new`, `changed`, or `removed`.
- `InvalidatedEventBody::Area` maps invalidated areas to DAP strings.
- `MemoryEventBody` serializes memory reference, offset, and count.
- `StoppedReason` maps adapter stop reasons to DAP reason strings.
- `StoppedEventBody` serializes stopped event details and optional breakpoint IDs.

## Control Flow
Each `toJSON` function builds a JSON object and includes optional fields only when present or non-default. Stopped reasons are asserted not to be uninitialized before conversion. Memory references are encoded through the shared helper to produce DAP-compatible address strings.

## Dependencies
The file depends on `ProtocolEvents.h`, `JSONUtils.h`, LLDB invalid constants, LLVM JSON, and LLVM unreachable/error utilities.

## Integration Points
Event helpers and adapter state-machine code use these serializers when sending capability, module, invalidated, memory, and stopped events over the DAP connection.

## Risks
Uninitialized stopped reasons trigger an assertion in debug builds and serialize to an empty string only through an unreachable defensive case. Optional boolean fields are included only when true, matching DAP's default-false style but preventing explicit false emission.

## Test/Build Signals
Tests should cover every enum-to-string mapping, optional field omission, memory-reference formatting, stopped event breakpoint IDs, and assertion-safe initialized stopped reasons. Build coverage requires protocol event declarations and JSON utilities.
