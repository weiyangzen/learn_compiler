# Research: sources/llvm-project/clang/lib/Driver/ToolChains/ZOS.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/ZOS.cpp`
Implements the z/OS `ToolChain`: default CC1 flags (`-faligned-alloc-unavailable`, hidden visibility, XL pragma-pack, no sized deallocation), external assembler/linker job construction, default runtime/C++ stdlib selection, system include discovery, and z/OS dataset-based libc++/LE/CSSLIB linking. Important knobs are `-mzos-hlq-{le,clang,csslib}=`, `-mzos-sys-include=`, `-shared`, `-nostdlib`/`-nodefaultlibs`, and env vars `_LD_SYSLIB` / `_LD_SIDE_DECKS`; integration is through `ToolChain`, `AddLinkerInputs`, `AddRunTimeLibs`, VFS existence checks, and `GetProgramPath("as")` / linker path resolution. Risks/study notes: behavior is highly installation/env-sensitive, libstdc++ is intentionally fatal/unimplemented, side-deck handling differs for shared vs non-shared outputs, and missing libc++ include directories are only surfaced via warning paths.
