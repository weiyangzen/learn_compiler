# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer.h

## Purpose
This header declares the central symbolizer interface used by sanitizers to map PCs and data addresses to modules, functions, files, and lines. It defines both the public data structures and the `Symbolizer` manager API.

## Important APIs/Data Structures
`AddressInfo`, `SymbolizedStack`, `DataInfo`, `LocalInfo`, and `FrameInfo` are the main data carriers. `Symbolizer` exposes `GetOrInit`, `LateInitialize`, `SymbolizePC`, `SymbolizeData`, `SymbolizeFrame`, `GetModuleNameAndOffsetForPC`, `Flush`, `Demangle`, hook registration, module refresh/lookup, and invalidation methods.

## Control Flow
Callers initialize or fetch the singleton symbolizer, request symbolization, and receive heap-managed metadata objects populated by the selected tool chain. Internally the class owns a mutex-protected ordered list of `SymbolizerTool`s and a cached module list that can be invalidated and refreshed.

## Dependencies
It depends on common runtime types, mutexes, intrusive lists, vectors, and module abstractions. Platform-specific behavior is delegated to `PlatformInit`, `PlatformDemangle`, and tool implementations.

## Integration Points
Stack printing, public `__sanitizer_symbolize_*` APIs, module lookup for crash reports, and local-variable symbolization all depend on this contract. Hook support also lets specific sanitizers bracket symbolization with custom logic.

## Risks
The API returns owned heap-backed strings and linked stacks, so callers must respect cleanup conventions or use the provided holder classes. Module caching means stale module lists are possible until invalidated or refreshed, especially around `dlopen`/`dlclose` behavior.

## Test/Build Signals
Important tests cover singleton initialization, module lookup, demangling fallback, tool-chain ordering, and cache invalidation after module changes. Successful report symbolization across platforms is the main end-to-end signal.
