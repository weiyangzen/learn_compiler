# Research: sources/llvm-project/clang/test/Driver/amdgpu-toolchain.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/amdgpu-toolchain.c`
Purpose: covers non-OpenMP AMDGPU toolchain behavior: assembler/link flows, DWARF version 5 default, unresolved-symbol passthrough, LTO plugin opts from target ID, `-fuse-ld=ld` normalization to `ld.lld`, relocatable vs shared linking, startup files, ROCm bitcode linking, and per-target runtime archives for profile/ubsan. Integration role: broad regression coverage for AMDGPU standalone driver behavior. Study note: the `-plugin-opt=mcpu` and `-mattr` checks are especially useful when tracking target-ID lowering into the linker plugin interface.
