# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Gnu.h

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Gnu.h`
- Purpose: declares the generic GNU tool classes, multilib detection result structures, GCC installation detector, and the `Generic_GCC` / `Generic_ELF` base toolchains.
- Important symbols/configuration: `DetectedMultilibs`, `findMIPSMultilibs`, `tools::gnutools::{Assembler,Linker,StaticLibTool}`, `tools::gcc::{Common,Preprocessor,Compiler,Linker}`, `Generic_GCC::GCCVersion`, `Generic_GCC::GCCInstallCandidate`, `GCCInstallationDetector`, and `Generic_ELF` extensibility points (`getDynamicLinker`, `addExtraOpts`).
- Dependencies/integration: exposes lazy CUDA/ROCm/SYCL installation detectors and protected helpers for multilib paths, multiarch paths, libc++/libstdc++ includes, and offload arg translation. This header is the main contract for ELF/GNU-derived toolchains.
- Risks/study notes: many behaviors are customizable through protected hooks and detector state, so reading derived toolchains requires understanding which `Generic_GCC` defaults they keep versus override.
