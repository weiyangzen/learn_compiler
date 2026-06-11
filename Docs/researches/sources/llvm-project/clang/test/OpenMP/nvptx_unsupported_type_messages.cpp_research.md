# Research: sources/llvm-project/clang/test/OpenMP/nvptx_unsupported_type_messages.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_unsupported_type_messages.cpp`
- Purpose: regression test for delayed OpenMP offload diagnostics on NVPTX when device code touches unsupported 128-bit types.
- Key configuration: dual RUN lines build host BC first, then parse as NVPTX device with `-fopenmp-is-target-device` and `-fopenmp-host-ir-file-path`; `_ARCH_PPC` switches `__float128` vs 128-bit `long double`.
- Important symbols: `T` and `boo` drive diagnostics for field, parameter, return, and expression use; `#pragma omp declare target` forces emission reachability; `ld_return*`, `ld_arg*`, `ld_use*`, `dead_*` cover static/inline/template/reference cases; `T1` with `__int128` is a contrast case.
- Dependencies/integration: exercises Clang Sema/device-side reachability analysis tied to host IR import and offload entry discovery.
- Risks/study notes: TODOs document known over-diagnosis for dead inline/static code; checks are intentionally sensitive to note chains like “defined here” / “called by”; host-only 128-bit use after `declare target` confirms diagnostics are scoped to device-emitted code, not ordinary host compilation.
