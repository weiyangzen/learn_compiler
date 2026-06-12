# Research: sources/llvm-project/lldb/tools/lldb-dap/ProtocolUtils.h

## Purpose

`ProtocolUtils.h` exposes utility functions for constructing DAP protocol objects from LLDB API objects and for formatting adapter-specific protocol values. It is the small public interface for the implementation in `ProtocolUtils.cpp`.

## Important APIs and Data Structures

- `CreateModule` returns an optional `protocol::Module` from an `SBTarget` and `SBModule`, with an `id_only` mode for removed module events.
- `CreateSource` returns an optional `protocol::Source` from an `SBFileSpec`.
- `IsAssemblySource` and `DisplayAssemblySource` classify source references and line entries for assembly fallback.
- `GetLoadAddressString` normalizes an LLDB address to a 16-digit hex string.
- `CreateThread` and `GetThreads` expose DAP thread object creation.
- `CreateExceptionBreakpointFilter` maps internal exception breakpoint configuration to protocol capabilities.
- `ConvertDebugInfoSizeToString` gives display strings for byte counts.
- `ApplyWatchpointMask` offsets watchpoint IDs by `8'000'000` to avoid collision with breakpoint IDs.

## Control Flow

The header itself declares the utility flow but does not execute it. Callers pass LLDB SB objects into these helpers at protocol boundary points, receive protocol structs or strings, and then serialize them through the JSON conversion layer.

## Dependencies

It depends on `ExceptionBreakpoint.h`, `Protocol/ProtocolTypes.h`, LLDB `SBAddress`, and LLDB scalar types. Those dependencies make the interface explicitly bridge internal lldb-dap breakpoint state, DAP protocol models, and public LLDB debugger objects.

## Integration Points

This header is included by code that emits modules, threads, sources, exception breakpoint filters, watchpoint breakpoint results, and address strings. It keeps request handlers from duplicating common SB-to-DAP mapping details.

## Risks

`ApplyWatchpointMask` is a fixed numeric scheme; if variable references, breakpoint IDs, or future DAP IDs overlap that range, clients could receive ambiguous IDs. Optional-return helpers require callers to handle invalid LLDB objects and missing module UUIDs. Assembly-source helpers depend on the shared convention that nonzero `sourceReference` means adapter-provided assembly content.

## Test and Build Signals

Compilation confirms all LLDB and protocol declarations are available. Behavioral signals come from thread, module, source, watchpoint, and exception-breakpoint DAP tests, especially removed module events, watchpoint ID reporting, and assembly source display scenarios.
