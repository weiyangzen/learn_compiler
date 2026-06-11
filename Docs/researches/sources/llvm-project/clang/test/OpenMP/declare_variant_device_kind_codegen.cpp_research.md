# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_device_kind_codegen.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_device_kind_codegen.cpp`
- Purpose: device-kind variant codegen for `host/cpu/nohost` subsets, including priority, methods, static/internal linkage, and `extern "C"` functions.
- Important symbols/config: macros `SUBSET/CORRECT/WRONG` switch expectations under `HOST`, `CPU`, `NOHOST`; functions `bar`, `baz`, `call`, `prio_`, `prio1_`, `fn_linkage*`, `fn2`, plus methods in `SpecialFuncs` and `SpecSpecialFuncs`.
- Dependencies/integration: runs in host-only and split host/device modes across x86_64/aarch64/ppc64le; checks no alias emission and that correct variant bodies are emitted/selected.
- Risks/study notes: priority resolution between overlapping `kind(...)` sets is a central theme; this file is useful for understanding subset specificity and score-free tie breaking.
