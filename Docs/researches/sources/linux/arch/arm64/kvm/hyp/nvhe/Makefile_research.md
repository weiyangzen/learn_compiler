# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/Makefile

## Purpose
This makefile defines how the nVHE hypervisor is compiled, partially linked, relocated, symbol-prefixed, and finally packaged into `kvm_nvhe.o` for inclusion in `vmlinux`.

## Important APIs/Data Structures
- Key build variables: `asflags-y`, `ccflags-y`, `hyp-obj-y`, `hyp-obj`, `obj-y`, and the `HYPREL`/`HYPCOPY` rules.
- Build products include `kvm_nvhe.tmp.o`, `kvm_nvhe.rel.o`, `kvm_nvhe.o`, `hyp.lds`, and `hyp-reloc.S`.

## Control Flow
- Sources are first compiled to `.nvhe.o` objects to avoid collisions with VHE objects.
- A generated linker script prefixes sections with `.hyp`, then a partial link produces `kvm_nvhe.tmp.o`.
- `gen-hyprel` scans relocations targeting hyp code/data and emits `hyp-reloc.S`.
- That relocation object is linked back in, then `objcopy --prefix-symbols=__kvm_nvhe_` namespaces all symbols for the final object.
- The makefile also strips incompatible profiling/ftrace/SCS/unwind flags and optionally enables UBSAN trap mode.

## Dependencies
- Depends on `gen-hyprel`, `hyp.lds.S`, many shared ARM64 and generic library objects, and kbuild partial-link behavior.

## Integration Points
- This is the authoritative packaging path for all nVHE code in the ARM64 KVM build.
- The top-level `hyp/Makefile` includes this subtree.

## Risks
- The multi-stage link/relocation process is delicate; toolchain behavior changes can break relocation enumeration or symbol rewriting.
- Comments note explicit assumptions about linker flag ordering and unsupported LLVM profile sections.

## Test/Build Signals
- The build itself is the main signal: each stage must succeed for nVHE to link.
- The file contains extensive comments documenting expected intermediate artifacts, which helps diagnose failures.
