# Research: sources/llvm-project/lldb/tools/lldb-dap/ProtocolUtils.cpp

## Purpose

`ProtocolUtils.cpp` implements helper functions that translate LLDB SB API objects into lldb-dap protocol objects and user-visible strings. It centralizes module, source, thread, exception-filter, address, debug-info-size, and assembly-source decisions used by request handlers and event emitters.

## Important APIs and Data Structures

- `CreateModule` maps `SBModule` data into `protocol::Module`, including UUID, path, symbol status, symbol file path, load address, version, and debug info size.
- `CreateSource` converts `SBFileSpec` into `protocol::Source` with name and resolved path.
- `IsAssemblySource` identifies synthetic assembly sources by positive `sourceReference`.
- `DisplayAssemblySource` applies debugger disassembly-display settings to a line entry.
- `GetLoadAddressString` returns a fixed-width hex load address string.
- `CreateThread` and `GetThreads` produce DAP thread objects, honoring custom LLDB thread formatting and queue names.
- `CreateExceptionBreakpointFilter` converts an `ExceptionBreakpoint` into a DAP filter.
- `ConvertDebugInfoSizeToString` formats byte counts as B, KB, MB, or GB.

## Control Flow

Module conversion validates target/module/UUID first, optionally returns an ID-only module, then gathers file path, compile-unit and symbol metadata, recursive debug section size, load address, and version. Source conversion validates the file spec and resolves its path. Thread collection locks the target API mutex, iterates process threads, and formats each thread name. Assembly display logic first checks the debugger's stop-disassembly mode, then falls back to assembly for missing, compiler-generated, invalid, or unavailable source.

## Dependencies

The implementation depends on `ProtocolUtils.h`, `JSONUtils.h`, `LLDBUtils.h`, LLDB SB APIs for debugger, declarations, formats, mutexes, streams, targets, threads, modules, sections, file specs, and line entries, plus LLVM formatting/string helpers. It uses `PATH_MAX` from `lldb/Host/PosixApi.h` for platform path buffers.

## Integration Points

Request and event code use these helpers to populate DAP `modules`, `loadedSources`, `threads`, stack-source fallback, and exception breakpoint capability responses. `Watchpoint.cpp` uses the watchpoint ID mask declared in the header. `CreateModule` integrates with clients that display module tables and custom debug-info-size columns.

## Risks

Path handling depends on fixed `PATH_MAX` buffers and `SBFileSpec` path sizes. `CreateModule` drops modules without UUIDs, which is useful for stable DAP IDs but can hide unusual modules. Recursive debug-section size relies on section name prefixes and may miss nonstandard debug sections. Thread formatting is user-configurable, so invalid custom formats fall back to inferred names. Assembly-source decisions must remain consistent with source-reference management elsewhere.

## Test and Build Signals

Useful signals include module events with stable UUID IDs, correct symbol-loaded status and symbol file paths, formatted thread names for named, queued, and unnamed threads, valid resolved source paths, assembly fallback behavior under different stop-disassembly settings, and unit or integration coverage for debug-info-size formatting boundaries.
