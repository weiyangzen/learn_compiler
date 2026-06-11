# Research: sources/llvm-project/clang/lib/Driver/ToolChains/SYCL.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/SYCL.cpp`
- Purpose: implements SYCL runtime discovery and a SYCL device toolchain that delegates many policies to a host toolchain while filtering unsupported device options.
- Important symbols: `SYCLInstallationDetector`, `addSYCLIncludeArgs`, `getUnsupportedOpts`, `SYCLToolChain` ctor, `TranslateArgs`.
- Dependencies: VFS/path APIs, host `ToolChain`, option table/derived arg list machinery.
- Integration role: finds `LLVMSYCL.lib` or `libLLVMSYCL.so`, adds SYCL headers, warns about unsupported device options, and rewrites forwarded args for device compilation while preserving host target options/includes/stdlib selection.
- Risks: installation detection assumes specific relative install layouts and `DriverDir.starts_with(SysRoot)`; unsupported-option filtering has special-case escape for `-fsanitize=address`, so option propagation is nuanced.
- Study notes: `TranslateArgs` is the critical path: it edits the device arg list rather than building a new policy from scratch.
