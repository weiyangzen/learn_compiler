# Research: sources/llvm-project/clang/lib/Driver/Distro.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/Driver/Distro.cpp`
- Purpose: Detects Linux distribution/codename information from the filesystem.
- Important symbols/config: `DetectOsRelease`, `DetectLsbRelease`, `DetectDistro`, `GetDistro`, and `Distro::Distro` ctor. Supports many Ubuntu codenames, RHEL major versions, Debian major/codename mappings, Fedora/OpenSUSE/Gentoo/Arch/Alpine/Exherbo.
- Dependencies: LLVM VFS for file reads, `MemoryBuffer`, `StringSwitch`, host/process triple APIs.
- Integration role: Supplies distro classification used by driver/toolchain logic when targeting Linux.
- Risks: Detection is heuristic and string-based; real filesystem results are cached in a function-local static, so host distro is effectively process-global; cross-compiling from non-Linux hosts to Linux skips detection on real FS by design.
- Study notes: This code is intentionally conservative. In tests with in-memory VFS, distro detection is re-run and not cached globally.
