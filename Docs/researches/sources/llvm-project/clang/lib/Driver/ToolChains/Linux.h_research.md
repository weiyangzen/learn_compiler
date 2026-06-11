# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Linux.h

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Linux.h`
- Purpose: declares the Linux toolchain interface and override surface.
- Important symbols:
  - Overrides for multiarch naming, include path setup, CUDA/HIP/SYCL/IAMCU includes, offload runtime libs, runtime/debug/stdlib defaults, PIE/math errno/sanitizer policy, effective triple, sysroot, target options, dynamic linker, extra linker opts, and default linker.
  - `ExtraOpts` stores linker flags accumulated by distro/target policy.
- Dependencies: `Gnu.h`, `ToolChain.h`.
- Integration role: this is the API contract for the primary Linux driver implementation and a base for further specializations such as Hexagon and LFI.
- Risks: many downstream toolchains inherit this broad behavior; subtle base-class changes can affect multiple targets.
- Study notes: the header is a good index of Linux-specific policy knobs before diving into the large `.cpp`.
