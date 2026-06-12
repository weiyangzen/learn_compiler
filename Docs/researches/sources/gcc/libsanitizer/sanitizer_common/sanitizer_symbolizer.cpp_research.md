# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer.cpp

## Purpose
This file implements the common storage and object-lifecycle pieces of the sanitizer symbolizer subsystem. It owns the heap-managed representations of symbolized addresses, frames, and data, plus shared `Symbolizer` object state initialization.

## Important APIs/Data Structures
Important types and methods are `AddressInfo` with `Clear` and `FillModuleInfo`, `SymbolizedStack::New` and `ClearAll`, `DataInfo::Clear`, `FrameInfo::Clear`, `Symbolizer::AddHooks`, `InvalidateModuleList`, `ModuleNameOwner::GetOwnedCopy`, and the RAII helper `SymbolizerScope`.

## Control Flow
This file mostly manages object lifetime rather than performing symbolization itself. `SymbolizerScope` saves and restores `errno` while invoking optional start/end hooks, and `ModuleNameOwner` interns module-name strings under the symbolizer mutex to return stable pointers across calls.

## Dependencies
It depends on internal allocation, common runtime helpers, string duplication/freeing, and declarations from `sanitizer_symbolizer_internal.h`. It also relies on the static members declared in `sanitizer_symbolizer.h`.

## Integration Points
`sanitizer_symbolizer_libcdep.cpp` and platform-specific symbolizer backends build on these data structures. Anything that consumes symbolized stacks, globals, or locals relies on the clear/free semantics established here.

## Risks
The file uses recursive `ClearAll` on linked `SymbolizedStack` nodes, so extremely deep inline-frame chains could in principle create recursive teardown depth. Stable module-name interning is linear-search based, which is acceptable for current scale but can become a performance bottleneck under heavy symbolization.

## Test/Build Signals
Useful tests cover repeated module-name ownership returning stable pointers, hook invocation/restoration of `errno`, and complete cleanup of symbolized stacks and frame locals without leaks.
