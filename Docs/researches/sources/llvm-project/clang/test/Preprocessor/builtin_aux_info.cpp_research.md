# Research: sources/llvm-project/clang/test/Preprocessor/builtin_aux_info.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/builtin_aux_info.cpp`
Purpose: ensures `__has_builtin` on OpenMP device compilation does not leak host builtins from `-aux-triple`. Important symbols/configuration: `-fopenmp-is-target-device` on `spirv64`, `nvptx64`, `amdgcn`, `aarch64` with `-aux-triple x86_64-linux-unknown`; checks `__builtin_ia32_pause` is unavailable. Dependencies: OpenMP offload compilation pipeline and builtin lookup logic. Integration role: preserves device/host separation in preprocessor feature queries. Risks: aux-target plumbing can accidentally expose host-only builtin namespaces. Study notes: “GOOD” means target-side builtin tables win over auxiliary triple.
