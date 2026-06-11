# Research: sources/llvm-project/clang/test/Driver/solaris-ld-sld.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-ld-sld.c`
Purpose: runtime-environment test that on Solaris the driver invokes the native linker instead of a fake `ld` injected through `PATH`. The only source symbol is a trivial `main`; integration role is host-tool resolution correctness on a real Solaris system. Risk: environment-dependent, hence guarded by `REQUIRES: system-solaris`.
