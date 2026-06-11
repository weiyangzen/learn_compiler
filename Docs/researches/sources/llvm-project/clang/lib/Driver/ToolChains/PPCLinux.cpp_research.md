# Research: sources/llvm-project/clang/lib/Driver/ToolChains/PPCLinux.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/PPCLinux.cpp`
- Purpose: adds PPC/Linux-specific validation around long-double ABI support and wrapper headers.
- Important symbols: `GlibcSupportsFloat128`, `PPCLinuxToolChain` ctor, `supportIBMLongDouble`, `SupportIEEEFloat128`, `AddClangSystemIncludeArgs`.
- Dependencies: `Linux` base, GCC installation metadata, dynamic linker path resolution, filesystem realpath logic.
- Integration role: warns when requested `-mabi=` long-double mode is unsupported by libc/glibc/C++ stdlib setup; prepends `ppc_wrappers` headers.
- Risks: glibc version parsing is filename-based and assumes `ld-2.xx` / `ld64.so` naming; support checks depend on current linker path and GCC version, so environment/layout changes can change diagnostics.
- Study notes: this file is policy/diagnostic-heavy rather than command-construction-heavy; the main ABI risk is mismatch between chosen long-double mode and shipped libraries.
