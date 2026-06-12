# Research: sources/linux/arch/sh/kernel/cpu/irq/Makefile

## Purpose
Declares how this SH architecture slice participates in the kernel build, either by selecting objects, generated headers, or generic UAPI forwarding.

## Important APIs/Data Structures
- Build assignment: `obj-y					+= imask.o`.
- Build assignment: `obj-$(CONFIG_CPU_HAS_IPR_IRQ)		+= ipr.o`.

## Control Flow
There is no runtime control path here. Kbuild reads the assignments top to bottom and uses them to decide which objects, headers, or subdirectories enter the final build for the selected SH configuration.

## Dependencies
- Consumed by the Linux Kbuild system during architecture-specific compilation.

## Integration Points
- Selects or exposes `imask.o`.
- Selects or exposes `ipr.o`.

## Risks
Because these lines define object inclusion and generated-header policy, a small typo can silently drop CPU support, omit exception code, or expose the wrong UAPI surface.

## Test/Build Signals
- Successful `make ARCH=sh` compilation depends on these assignments resolving to real objects and headers.
- Link failures or missing exported headers are the immediate build-time signal when this metadata drifts.
