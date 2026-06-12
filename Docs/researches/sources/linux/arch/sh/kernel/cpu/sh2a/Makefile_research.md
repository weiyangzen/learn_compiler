# Research: sources/linux/arch/sh/kernel/cpu/sh2a/Makefile

## Purpose
Declares how this SH architecture slice participates in the kernel build, either by selecting objects, generated headers, or generic UAPI forwarding.

## Important APIs/Data Structures
- Build assignment: `obj-y	:= common.o probe.o opcode_helper.o`.
- Build assignment: `obj-$(CONFIG_SH_FPU)	+= fpu.o`.
- Build assignment: `obj-$(CONFIG_CPU_SUBTYPE_SH7201)	+= setup-sh7201.o clock-sh7201.o`.
- Build assignment: `obj-$(CONFIG_CPU_SUBTYPE_SH7203)	+= setup-sh7203.o clock-sh7203.o`.
- Build assignment: `obj-$(CONFIG_CPU_SUBTYPE_SH7263)	+= setup-sh7203.o clock-sh7203.o`.
- Build assignment: `obj-$(CONFIG_CPU_SUBTYPE_SH7264)	+= setup-sh7264.o clock-sh7264.o`.
- Build assignment: `obj-$(CONFIG_CPU_SUBTYPE_SH7206)	+= setup-sh7206.o clock-sh7206.o`.
- Build assignment: `obj-$(CONFIG_CPU_SUBTYPE_SH7269)	+= setup-sh7269.o clock-sh7269.o`.

## Control Flow
There is no runtime control path here. Kbuild reads the assignments top to bottom and uses them to decide which objects, headers, or subdirectories enter the final build for the selected SH configuration.

## Dependencies
- Consumed by the Linux Kbuild system during architecture-specific compilation.

## Integration Points
- Selects or exposes `fpu.o`.
- Selects or exposes `setup-sh7201.o clock-sh7201.o`.
- Selects or exposes `setup-sh7203.o clock-sh7203.o`.
- Selects or exposes `setup-sh7203.o clock-sh7203.o`.
- Selects or exposes `setup-sh7264.o clock-sh7264.o`.
- Selects or exposes `setup-sh7206.o clock-sh7206.o`.
- Selects or exposes `setup-sh7269.o clock-sh7269.o`.
- Selects or exposes `setup-mxg.o clock-sh7206.o`.

## Risks
Because these lines define object inclusion and generated-header policy, a small typo can silently drop CPU support, omit exception code, or expose the wrong UAPI surface.

## Test/Build Signals
- Successful `make ARCH=sh` compilation depends on these assignments resolving to real objects and headers.
- Link failures or missing exported headers are the immediate build-time signal when this metadata drifts.
