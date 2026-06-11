# Research: sources/llvm-project/clang/lib/Driver/ToolChains/HIPSPV.h

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/HIPSPV.h`
- Purpose: declares the HIPSPV linker tool and `HIPSPVToolChain`.
- Important symbols/configuration: `HIPSPVToolChain` supports both host-backed and standalone construction, overrides include/device-lib/debug-info/sanitizer hooks, uses integrated assembler, reports cross-compiling, disables profiling, and keeps PIC/PIE defaults off.
- Dependencies/integration: `HostTC` is optional, but `getAuxTriple()` asserts it exists, so callers must distinguish offloading and standalone usage correctly. `buildLinker()` installs the SPIR-V linker implementation from `HIPSPV.cpp`.
- Risks/study notes: the nullability split around `HostTC` is a key integration detail; several driver behaviors intentionally fall back to base `ToolChain` behavior when no host toolchain is attached.
