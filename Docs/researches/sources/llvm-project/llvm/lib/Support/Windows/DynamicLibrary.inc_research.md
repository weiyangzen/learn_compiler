# Research: sources/llvm-project/llvm/lib/Support/Windows/DynamicLibrary.inc

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/DynamicLibrary.inc`
- Purpose: Windows implementation of dynamic library loading and symbol lookup, including process-wide symbol search.
- Important symbols/config: `DynamicLibrary::HandleSet::{DLOpen,DLClose,DLSym}`, `GetProcessModules`, `DoSearch`, and `explicit_symbols.inc`; `DLSym` on the pseudo-process handle enumerates loaded modules and searches the executable first, then DLLs in reverse order.
- Dependencies/integration/risks/study notes: depends on Win32 loader APIs, UTF conversion, and `psapi`; behavior intentionally differs from POSIX for duplicate symbol resolution to better match Windows runtime-linker behavior, and explicit symbol hooks cover runtime/JIT cases where normal dynamic lookup is insufficient.
