# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_mac.h

## Purpose
Declares the Apple-specific sanitizer symbolizer tools used by the POSIX symbolizer selection layer. It keeps the Darwin `dladdr` fallback and `atos` subprocess symbolizer behind the `SANITIZER_APPLE` platform gate.

## Important APIs and Data Structures
`DlAddrSymbolizer` is a final `SymbolizerTool` with `SymbolizePC` and `SymbolizeData` overrides. `AtosSymbolizer` is another final `SymbolizerTool` with a constructor accepting the `atos` path and `LowLevelAllocator`, plus PC and data symbolization overrides. `AtosSymbolizerProcess` is forward-declared so the header does not expose subprocess implementation details.

## Control Flow
This header contains declarations only. At runtime, the POSIX platform initializer can instantiate `AtosSymbolizer` when an `atos` path is configured or discovered, and can append `DlAddrSymbolizer` as a Darwin fallback. Calls then dispatch through the common `SymbolizerTool` virtual interface.

## Dependencies
The header includes `sanitizer_platform.h` for `SANITIZER_APPLE` and `sanitizer_symbolizer_internal.h` for `SymbolizerTool`, `SymbolizedStack`, `DataInfo`, and allocator-related declarations.

## Integration Points
`sanitizer_symbolizer_posix_libcdep.cpp` includes this file to construct Darwin tools. `sanitizer_symbolizer_mac.cpp` provides the method definitions. The classes integrate with `IntrusiveList<SymbolizerTool>` consumed by `Symbolizer`.

## Risks
Because declarations are Apple-only, non-Apple callers must remain guarded or they will fail to compile. The private raw `AtosSymbolizerProcess *` expresses non-owning-looking ownership that is actually allocator-backed and intentionally leaked; future refactors must preserve sanitizer low-level allocation constraints.

## Test and Build Signals
The primary build signal is successful Apple compiler-rt sanitizer builds. Link failures would indicate mismatches with the implementation file or improper use outside `SANITIZER_APPLE`. Runtime signal is correct tool ordering in Darwin symbolized reports.
