# Research: sources/llvm-project/clang/lib/Driver/ToolChains/OHOS.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/OHOS.h`
- Purpose: declares the OHOS toolchain interface and its default behavior.
- Important symbols: `OHOS`, `GetRuntimeLibType`, `GetCXXStdlibType`, `computeSysRoot`, `getDynamicLinker`, `getCompilerRT`, `addExtraOpts`, `getRuntimePaths`.
- Dependencies: extends `Generic_ELF`, uses `tools::gnutools::{Linker,Assembler}` as builders.
- Integration role: sets native LLVM support, compiler-rt/libc++ defaults, PIE default true, unwind default to compiler-rt, and exposes OHOS-specific runtime/include/lib path hooks.
- Risks: `SelectedMultilib` is private state depended on by multiple path-building methods; bad selection affects most runtime paths.
- Study notes: header makes clear that OHOS is closer to a custom Linux-like ELF target than a reuse of `Linux` proper.
