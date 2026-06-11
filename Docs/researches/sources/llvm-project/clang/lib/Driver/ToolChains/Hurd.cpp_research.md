# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Hurd.cpp

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hurd.cpp`
- Purpose: implements GNU/Hurd-specific path discovery, dynamic linker selection, include setup, and GCC multiarch adaptation.
- Important symbols/config:
  - `getMultiarchTriple()` maps target arches to Debian/Hurd-style triples like `i386-gnu`, `x86_64-gnu`, `aarch64-gnu`.
  - `getOSLibDir()` selects `lib32`, `lib`, or `lib64` depending on arch.
  - Constructor configures GCC installation, multilib selection, program paths, `ExtraOpts` (`--build-id` when enabled), and extensive library search paths.
  - `getDynamicLinker()` returns per-arch loader paths.
  - `AddClangSystemIncludeArgs()` handles resource includes, configured `C_INCLUDE_DIRS`, multilib includes, multiarch `/usr/include/<triple>`, and fallback `/include` + `/usr/include`.
- Dependencies: `Generic_ELF`/`Generic_GCC`, config macros, VFS/path helpers.
- Integration role: similar to Linux but with Hurd-specific multiarch naming and loader/search-path conventions.
- Risks:
  - Path search ordering is tuned to mimic GCC behavior and is therefore convention-sensitive.
  - Multiarch detection for x86 depends on filesystem existence checks.
  - `ExtraOpts` only gets build-id handling here; linker behavior otherwise comes from generic GNU tools.
- Study notes: compare with `Linux.cpp`; Hurd mostly reuses the Linux/GCC strategy but swaps in different triple spelling and loader rules.
