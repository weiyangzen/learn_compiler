# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_mac.h

## Purpose
This header declares the Apple-specific symbolizer tools implemented in `sanitizer_symbolizer_mac.cpp`. It isolates Darwin-only symbolization types from the rest of the sanitizer symbolizer stack.

## Important APIs/Data Structures
- `DlAddrSymbolizer`: final `SymbolizerTool` subclass exposing `SymbolizePC` and `SymbolizeData`.
- `AtosSymbolizer`: final `SymbolizerTool` subclass constructed from an external tool path and a `LowLevelAllocator`.
- `AtosSymbolizerProcess`: forward declaration used to hide the subprocess implementation from users of the header.

## Control Flow
- There is no executable logic here; the file defines the object model used by the Apple symbolizer implementation.
- Callers instantiate `AtosSymbolizer` with a resolved path and allocator, then dispatch through the virtual `SymbolizerTool` interface.
- `DlAddrSymbolizer` participates as a fallback tool in the ordered symbolizer chain.

## Dependencies
- Guarded by `SANITIZER_APPLE`.
- Depends on `sanitizer_symbolizer_internal.h` for `SymbolizerTool`, `SymbolizedStack`, `DataInfo`, and allocator types.

## Integration Points
- Included by `sanitizer_symbolizer_posix_libcdep.cpp` to construct Apple-specific tool choices.
- Shares the common `SymbolizerTool` interface with LLVM symbolizer, libbacktrace, markup, and internal symbolizer implementations.

## Risks
- The header intentionally exposes only abstract tool entry points; misuse is mostly limited to constructing these classes on unsupported platforms.
- Since `AtosSymbolizerProcess` is opaque here, lifecycle assumptions are enforced only in the `.cpp` implementation.

## Test/Build Signals
- Compilation depends on Apple platform defines being active.
- The small surface area suggests most validation comes from integration tests that exercise symbolizer selection and report rendering on Darwin.
