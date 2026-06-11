# Research: sources/llvm-project/llvm/lib/Support/Unix/DynamicLibrary.inc

Source group: `group-006391-1cfcfd1bd261`
Grouped report: `Docs/researches/groups/group-006391-1cfcfd1bd261_research.md`

## `sources/llvm-project/llvm/lib/Support/Unix/DynamicLibrary.inc`
- Purpose: Unix implementation hooks for `DynamicLibrary` using `dlopen`/`dlsym`/`dlclose`, plus fallback symbol lookup for a few well-known globals.
- Important symbols/config: `DynamicLibrary::HandleSet::{~HandleSet,DLOpen,DLClose,DLSym}`, `DoSearch`, `HAVE_DLOPEN`, platform branches for `__CYGWIN__`, `__APPLE__`, `__GLIBC__`.
- Dependencies: libc `dlfcn.h`; LLVM uses `llvm::reverse`, `DynamicLibrary::Invalid`, `DynamicLibrary::SearchOrder`.
- Integration role: backs LLVM’s runtime DSO loading and process/global symbol resolution; destructor also resets `SearchOrder` to linker default after shutdown.
- Risks: loads with `RTLD_LAZY | RTLD_GLOBAL`, so symbol visibility is broad; missing `dlopen` support degrades to inert behavior; explicit symbol table in `DoSearch` is intentionally tiny and platform-specific.
- Study note: `DoSearch` exists because some symbols are awkward to find through normal dynamic lookup, especially on Darwin/glibc edge cases.
