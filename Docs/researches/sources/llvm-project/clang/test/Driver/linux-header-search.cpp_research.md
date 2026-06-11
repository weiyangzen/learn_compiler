# Research: sources/llvm-project/clang/test/Driver/linux-header-search.cpp

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linux-header-search.cpp`
Purpose: exercises header-search path construction on Linux for libc++, libstdc++, sysroots with and without trailing slash, Gentoo layouts, Debian multiarch, musl-like cases, OpenEmbedded, Cray, and loongarch/mips-specific trees. Important symbols are the exact `-internal-isystem` and `-internal-externc-isystem` chains passed to cc1; integration role is frontend include-path discovery independent of linking. Study note: this is the primary reference for Linux header-search heuristics and distro-specific path conventions.
