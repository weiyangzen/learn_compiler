# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer.cpp

## Purpose
Implements common symbolizer result object lifetime, module-name ownership, hook scope, and singleton storage.

## Important APIs/Data Structures
- `AddressInfo::Clear` and `FillModuleInfo` manage module/function/file fields and UUID data.
- `SymbolizedStack::New` and `ClearAll` allocate and free linked frames.
- `DataInfo::Clear` and `FrameInfo::Clear` free owned strings/local data.
- `Symbolizer::ModuleNameOwner` returns stable owned module-name pointers.
- `SymbolizerScope` runs start/end hooks and preserves `errno`.

## Control Flow
Construction zeros result structures and initializes unknown offsets. Clear methods free internal strings and reset state. Module-name ownership caches the last match, then linearly searches stored copies before duplicating. `SymbolizerScope` calls hooks around tool operations and restores `errno` on destruction.

## Dependencies
Depends on internal allocator/free, libc string helpers, placement new, platform macros, and `sanitizer_symbolizer_internal.h`.

## Integration Points
Used by all concrete symbolizer tools and stacktrace printing. Stable module-name pointers support callers that store or compare module names after module unload.

## Risks
`SymbolizedStack::ClearAll` is recursive and could recurse through many inline frames, though typical depth is small. `ModuleNameOwner` linear search can become a bottleneck with many modules. Hook registration is single-use and enforced by `CHECK`.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should include cleanup leak checks, repeated module-name lookups, hook errno preservation, and UUID propagation from loaded modules.
