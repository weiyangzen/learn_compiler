# Research: sources/llvm-project/clang/lib/Driver/XRayArgs.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Driver/XRayArgs.cpp`
Parses, validates, and re-emits XRay-related driver flags: target support for `-fxray-instrument`, DSO mode via `-fxray-shared`, bundle parsing for `-fxray-instrumentation-bundle`, attribute/special-case list files, function grouping flags, and supported runtime modes. It depends on `ToolChain`, `Driver` diagnostics, PIC parsing from `CommonArgs`, VFS file existence, and then integrates by appending CC1 args in `addArgs`. Risks/study notes: supported architectures and modes are hardcoded, file validation is existence-only, and bundle/mode CSV parsing is order-sensitive (`none` clears current state but later values can re-add behavior).
