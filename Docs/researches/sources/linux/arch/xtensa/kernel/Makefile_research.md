# Research: sources/linux/arch/xtensa/kernel/Makefile

## Purpose
- Defines the Xtensa kernel subdirectory build graph and the special linker-script post-processing needed for Xtensa literal pools.

## Important APIs/Data Structures
- Core object lists under `obj-y` and feature-gated additions for MMU, PCI, modules, function tracing, SMP, perf, hw breakpoints, jump labels, and hibernation.
- Custom `sed-y`, `cmd__cpp_lds_S`, and `vmlinux.lds` generation rule that rewrites text-section patterns to include matching `.literal` sections.

## Control Flow
- Normal Kconfig conditionals decide which C or assembly objects are built into the arch kernel.
- The linker-script path is customized because Xtensa `L32R` literal references require literals to stay close enough to text; the sed expressions rewrite the generic script output to keep `.literal` and `.text` together.

## Dependencies
- Depends on Kbuild infrastructure, the Xtensa linker-script source `vmlinux.lds.S`, and the ISA limitation on literal reach distance.

## Integration Points
- Sits at the center of how every file in this subset becomes part of the final Xtensa kernel image.

## Risks
- The literal-pool rule is arch-critical. If those sed transforms drift, the kernel may still build but later fail to link or boot due to out-of-range literal loads.

## Test/Build Signals
- Build signal is successful generation of `vmlinux.lds` and correct object selection under different configs.
- Runtime-adjacent signal is a bootable image whose literal references remain in range.
