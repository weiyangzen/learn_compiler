# Research: sources/llvm-project/llvm/include/llvm/Support/DynamicLibrary.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/DynamicLibrary.h`
- Purpose: portable API for loading shared libraries and resolving symbols, including explicit symbol injection.
- Important symbols: `sys::DynamicLibrary`, `getPermanentLibrary`, `addPermanentLibrary`, `getLibrary`, `closeLibrary`, `SearchForAddressOfSymbol`, `AddSymbol`, `SearchOrdering`, `SearchOrder`.
- Configuration: distinguishes permanent libraries from closeable libraries; search order can prefer linker symbols or loaded libraries in different sequences.
- Dependencies: `Compiler.h`, `<string>`, forward-declared `StringRef`.
- Integration role: core plugin/runtime extension mechanism across platforms, including Windows-specific support for registering main-program symbols.
- Risks: ownership/lifetime semantics differ between permanent and regular loads; invalid-handle state uses a sentinel address, not `nullptr`, so callers must use `isValid()`.
- Study notes: the public API is intentionally OS-neutral; platform-specific handle semantics are hidden behind `void *Data`.
