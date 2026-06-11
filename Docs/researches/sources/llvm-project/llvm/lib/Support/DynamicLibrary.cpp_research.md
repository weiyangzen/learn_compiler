# Research: sources/llvm-project/llvm/lib/Support/DynamicLibrary.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/DynamicLibrary.cpp`
- Purpose: runtime dynamic library loading/symbol lookup abstraction, plus C API wrappers.
- Important symbols/config: `DynamicLibrary::HandleSet`, `getPermanentLibrary`, `getLibrary`, `closeLibrary`, `AddSymbol`, `SearchForAddressOfSymbol`, global `SearchOrder`, `OpenedHandles`, `OpenedTemporaryHandles`.
- Dependencies: OS-specific `Windows/DynamicLibrary.inc` or `Unix/DynamicLibrary.inc`, `StringMap`, `Mutex`, `llvm-c/Support.h`.
- Integration role: underlies JIT/plugin/runtime symbol resolution, with explicit-symbol override support ahead of OS lookup.
- Risks: relies on global mutable process-wide state protected by a mutex; duplicate-handling semantics differ for permanent vs temporary handles; search ordering flags materially affect which symbol definition wins.
- Study notes: “process” handle is tracked separately from opened library handles; `SearchForAddressOfSpecialSymbol` is an extra fallback after explicit and loaded-library searches.
