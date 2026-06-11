# Research: sources/llvm-project/clang/lib/Driver/ToolChains/VEToolchain.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/VEToolchain.cpp`
- Purpose: implements NEC VE Linux toolchain overrides for paths, headers, libc++, and exception model.
- Important symbols: `VEToolChain` ctor, `AddClangSystemIncludeArgs`, `addClangTargetOptions`, `AddClangCXXStdlibIncludeArgs`, `AddCXXStdlibLibArgs`, `GetExceptionModel`.
- Dependencies: `Linux` base, env vars `NCC_C_INCLUDE_PATH` and `NCC_CPLUS_INCLUDE_PATH`, resource/sysroot path helpers.
- Integration role: rewrites file search paths away from host defaults toward VE-specific sysroot locations, uses `nld` linker, prefers libc++ plus `unwind/pthread/dl`, disables profiling/blocks runtime, and forces `-nostdsysteminc`.
- Risks: heavy dependence on environment variables and `/opt/nec/ve` layout; header search behavior differs materially from generic Linux and can hide host headers only if env/sysroot are correct.
- Study notes: VE is a strong example of “override generic Linux search roots completely.”
