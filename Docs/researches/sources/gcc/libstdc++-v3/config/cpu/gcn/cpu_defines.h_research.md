# Research: sources/gcc/libstdc++-v3/config/cpu/gcn/cpu_defines.h

## Purpose
Carries GCN-specific build-time policy overrides, currently disabling weak references because AMDGPU relocation behavior breaks libitm transaction-clone references in static libstdc++ builds.

## Important APIs/Data Structures
Defines `_GLIBCXX_USE_WEAK_REF` to `0` and documents the motivating linker failure pattern tied to PR119369/PR69506-style relocations.

## Control Flow
There is no runtime logic. The file is a pure compile-time policy switch selected for GCN builds.

## Dependencies
Depends on the target using this `cpu_defines.h` during libstdc++ configuration and on downstream code honoring `_GLIBCXX_USE_WEAK_REF` when deciding whether to emit weak-reference based optimizations.

## Integration Points
Influences exception/string/runtime code paths that might otherwise rely on weak references or transactional clone symbols. It is part of the target-specific contract between configure results and the library sources.

## Risks
This header intentionally works around linker/toolchain behavior, so its main risk is drift: if the target or linker behavior changes, permanently disabling weak refs may leave performance or functionality on the table. Removing it prematurely would reintroduce link failures.

## Test/Build Signals
Build signal: selected for GCN platforms and validated by successful libstdc++ links on amdgcn-amdhsa targets. Test signal: the strongest signal is absence of the documented relocation failures in target build/test runs.
