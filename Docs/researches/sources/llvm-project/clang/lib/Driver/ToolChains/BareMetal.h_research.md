# Research: sources/llvm-project/clang/lib/Driver/ToolChains/BareMetal.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/BareMetal.h`
Purpose: declares the `BareMetal` toolchain class and its nested tool types for static archives and linking. Important API/configuration points: overrides for runtime/stdlib/unwind defaults, include path hooks, sysroot/compiler-rt discovery, sanitizer support, and `handlesTarget`; it also exposes `hasValidGCCInstallation`. Study note: the header shows the intended contract clearly: bare-metal is always cross-compiling, non-PIC by default, and uses explicit tool overrides rather than platform inheritance magic.
