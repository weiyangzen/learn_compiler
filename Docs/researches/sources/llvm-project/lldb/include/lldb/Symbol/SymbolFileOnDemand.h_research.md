# Research: sources/llvm-project/lldb/include/lldb/Symbol/SymbolFileOnDemand.h

## Purpose
`SymbolFileOnDemand.h` declares a wrapper symbol-file implementation that defers loading/parsing debug information until a client explicitly enables it. It is a performance layer around a concrete `SymbolFile`.

## Important APIs and Data Structures
`SymbolFileOnDemand` inherits `SymbolFile` and owns `std::unique_ptr<SymbolFile> m_sym_file_impl`. It tracks `m_debug_info_enabled` and `m_preload_symbols`. It overrides nearly the full `SymbolFile` interface, either gating behavior, forwarding to the backing implementation, or reporting on-demand state. `GetBackingSymbolFile` exposes the wrapped implementation, and `GetPluginName` returns `"ondemand"`.

## Control Flow
The wrapper starts with debug-info loading disabled. Clients can call `SetLoadDebugInfoEnabled` to hydrate or allow parsing in the backing symbol file. Many parse and lookup calls are overridden so the wrapper can decide whether to skip, defer, log, or forward. Some lightweight operations such as symtab access, object-file access, section-address changes, cache flags, type creation, and copying directly forward to the implementation.

## Dependencies
The header depends on `ObjectFile`, `SymbolContext`, `SymbolFile`, statistics, constants, flags, LLDB logging, mutex/optional/vector, and many symbol/type/variable forward declarations inherited from `SymbolFile`.

## Integration Points
This class integrates with module symbol-file selection as a transparent `SymbolFile`, while preserving access to the actual parser through `GetBackingSymbolFile`. It affects compile-unit enumeration, variable/type/function parsing, type-system access, unwind plan retrieval, statistics, and global lookup behavior by controlling when debug info is loaded.

## Risks
Because it forwards a very broad interface, missing or inconsistent forwarding can change behavior relative to the underlying symbol file. The enabled flag must be thread-safe in practice even though it is a plain bool in the declaration. Clients that call `GetBackingSymbolFile` may bypass on-demand policy. Statistics and cache flags must reflect backing behavior without accidentally forcing loads.

## Test/Build Signals
Tests should verify disabled-mode behavior, explicit enabling, lazy compile-unit/type/function/variable parsing, forwarding of object/symtab/cache APIs, `GetBackingSymbolFile` identity, logging paths, and statistics before and after hydration. Build signals include override coverage for the `SymbolFile` pure virtual surface.
