# Research: sources/llvm-project/clang/lib/Basic/Targets/NVPTX.cpp

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/NVPTX.cpp`
Builds NVPTX builtin tables and implements a constructor that parses explicit `+ptxNN` features, configures address spaces, half/bfloat support, data layout, and optionally mirrors a host target’s scalar type/atomic properties. `getTargetDefines` emits `__PTX__`, `__NVPTX__`, and CUDA arch macros only when a valid GPU arch is selected and the compilation mode is device-like; dependencies include `Cuda.h`, `TargetBuiltins`, and host target allocation via `AllocateTarget`. Risks: host-type copying is intentionally approximate to keep host/device macro sets aligned, and PTX version selection uses the last parsed `+ptxNN` rather than an explicit maximum policy.
