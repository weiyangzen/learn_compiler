# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer.h

## Purpose
Declares the central runtime symbolizer API that maps code/data addresses to modules, functions, files, lines, globals, and frame locals.

## Important APIs/Data Structures
- `AddressInfo`, `DataInfo`, `LocalInfo`, and `FrameInfo` own symbolization result strings.
- `SymbolizedStack` is a linked list supporting inline call frames.
- `SymbolizedStackHolder` manages cleanup.
- `Symbolizer` owns module lists, fallback modules, symbolizer tools, hooks, demangling, and module-name ownership.

## Control Flow
Callers use `Symbolizer::GetOrInit`, then request PC/data/frame symbolization or module lookup. The symbolizer refreshes module maps as needed, finds the relevant module, runs tools in fallback order, and returns owned result objects.

## Dependencies
Depends on sanitizer common module lists, mutexes, vectors, and platform-specific `PlatformInit`/demangle implementations.

## Integration Points
Stacktrace printing, public sanitizer symbolization interfaces, report generation, and global-variable diagnostics all depend on this API.

## Risks
All public methods serialize on `mu_`; symbolization can be slow or reentrant-sensitive. Result strings use internal allocation and must be cleared. Module list freshness depends on dlopen/dlclose invalidation or retry logic.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Symbolizer tests should cover inline frames, globals, frame locals, demangling, hooks, module refresh after dlopen, and missing-symbolizer fallback.
