# Research: sources/linux/arch/sh/kernel/cpu/Makefile

## Purpose
Declares how this SH architecture slice participates in the kernel build, either by selecting objects, generated headers, or generic UAPI forwarding.

## Important APIs/Data Structures
- Build assignment: `obj-$(CONFIG_CPU_SH2)		= sh2/`.
- Build assignment: `obj-$(CONFIG_CPU_SH2A)		= sh2a/`.
- Build assignment: `obj-$(CONFIG_CPU_SH3)		= sh3/`.
- Build assignment: `obj-$(CONFIG_CPU_SH4)		= sh4/`.
- Build assignment: `obj-$(CONFIG_CPU_SH4A)		+= sh4a/`.
- Build assignment: `obj-$(CONFIG_ARCH_SHMOBILE)	+= shmobile/`.
- Build assignment: `obj-$(CONFIG_SH_ADC)		+= adc.o`.
- Build assignment: `obj-$(CONFIG_SH_CLK_CPG_LEGACY)	+= clock-cpg.o`.

## Control Flow
There is no runtime control path here. Kbuild reads the assignments top to bottom and uses them to decide which objects, headers, or subdirectories enter the final build for the selected SH configuration.

## Dependencies
- Consumed by the Linux Kbuild system during architecture-specific compilation.

## Integration Points
- Selects or exposes `sh4a/`.
- Selects or exposes `shmobile/`.
- Selects or exposes `adc.o`.
- Selects or exposes `clock-cpg.o`.
- Selects or exposes `irq/ init.o clock.o fpu.o pfc.o proc.o`.

## Risks
Because these lines define object inclusion and generated-header policy, a small typo can silently drop CPU support, omit exception code, or expose the wrong UAPI surface.

## Test/Build Signals
- Successful `make ARCH=sh` compilation depends on these assignments resolving to real objects and headers.
- Link failures or missing exported headers are the immediate build-time signal when this metadata drifts.
