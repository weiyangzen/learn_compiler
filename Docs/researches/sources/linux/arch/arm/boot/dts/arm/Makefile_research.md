# Research: sources/linux/arch/arm/boot/dts/arm/Makefile

## Purpose
Collects DTB targets for ARM’s own reference and development platforms such as Integrator, RealView, Versatile, and Versatile Express.

## Important APIs/Data Structures
The important structures are grouped `dtb-$(CONFIG_ARCH_...)` assignments for `CONFIG_ARCH_INTEGRATOR`, `CONFIG_ARCH_MPS2`, `CONFIG_ARCH_REALVIEW`, `CONFIG_ARCH_VERSATILE`, and `CONFIG_ARCH_VEXPRESS`.

## Control Flow
Each architecture family appends its board DTBs conditionally. During a DTB build, only the platforms selected by configuration contribute targets, letting a single subtree cover multiple reference-platform generations.

## Dependencies
Depends on the named board `.dts` files and on their associated Kconfig architecture symbols. No overlays or subordinate directories are used in this subtree.

## Integration Points
This manifest is the reference-platform slice of the ARM DTS tree and is important for emulation, validation boards, and bring-up systems that often serve as baseline environments for kernel work.

## Risks
Because these are foundational reference boards, missing or stale entries can reduce test coverage for emulators and development hardware. The file also mixes several platform generations, so symbol ownership must remain clear.

## Test/Build Signals
A successful DTB build for selected reference platforms should emit the corresponding `integrator*`, `mps2-*`, `arm-realview-*`, `versatile-*`, and `vexpress-*` blobs. Failures usually arise from DTS include drift rather than complex make logic.
