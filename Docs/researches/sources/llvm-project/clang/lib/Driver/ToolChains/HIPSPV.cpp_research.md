# Research: sources/llvm-project/clang/lib/Driver/ToolChains/HIPSPV.cpp

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/HIPSPV.cpp`
- Purpose: implements HIP-on-SPIR-V linking and a SPIR-V-oriented HIP toolchain.
- Important symbols/configuration: `findPassPlugin` locates `libLLVMHipSpvPasses.so` from `--hipspv-pass-plugin` or `--hip-path`. `HIPSPV::Linker::constructLinkAndEmitSpirvCommand` links bitcode, optionally runs `opt -load-pass-plugin ... -passes=hip-post-link-passes`, then emits SPIR-V with translator flags chosen by triple OS/subarch (`ChipStar` gets different max-version/extension handling). `HIPSPVToolChain::addClangTargetOptions` marks device mode, disables loop/SLP vectorization as a translator workaround, defaults visibility to hidden, and links builtin bitcode device libs. `adjustDebugInfoKind` disables debug info entirely.
- Dependencies/integration: uses HIP utility helpers for temporary files, fatbin handling, and static device library unbundling; host-backed constructor delegates warnings/includes/stdlib/MSVC version/sanitizer acceptance to the host toolchain, while a standalone constructor exists for non-offloading use such as `clang-offload-linker`.
- Risks/study notes: this code is explicitly workaround-heavy for current SPIR-V translation limitations; sanitizers are only tolerated on the command line, not implemented for device code; missing `hip_path`, pass plugin, or `hipspv-<triple>.bc` device library yields diagnostics.
