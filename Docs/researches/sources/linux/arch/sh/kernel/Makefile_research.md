# Research: sources/linux/arch/sh/kernel/Makefile

## Purpose
Declares how this SH architecture slice participates in the kernel build, either by selecting objects, generated headers, or generic UAPI forwarding.

## Important APIs/Data Structures
- Build assignment: `obj-y	:= head_32.o debugtraps.o dumpstack.o				\`.
- Build assignment: `obj-$(CONFIG_HAS_IOPORT_MAP)	+= ioport.o`.
- Build assignment: `obj-y				+= sys_sh32.o`.
- Build assignment: `obj-y				+= cpu/`.
- Build assignment: `obj-$(CONFIG_VSYSCALL)		+= vsyscall/`.
- Build assignment: `obj-$(CONFIG_SMP)		+= smp.o`.
- Build assignment: `obj-$(CONFIG_SH_STANDARD_BIOS)	+= sh_bios.o`.
- Build assignment: `obj-$(CONFIG_KGDB)		+= kgdb.o`.

## Control Flow
There is no runtime control path here. Kbuild reads the assignments top to bottom and uses them to decide which objects, headers, or subdirectories enter the final build for the selected SH configuration.

## Dependencies
- Consumed by the Linux Kbuild system during architecture-specific compilation.

## Integration Points
- Selects or exposes `ioport.o`.
- Selects or exposes `sys_sh32.o`.
- Selects or exposes `cpu/`.
- Selects or exposes `vsyscall/`.
- Selects or exposes `smp.o`.
- Selects or exposes `sh_bios.o`.
- Selects or exposes `kgdb.o`.
- Selects or exposes `sh_ksyms_32.o module.o`.

## Risks
Because these lines define object inclusion and generated-header policy, a small typo can silently drop CPU support, omit exception code, or expose the wrong UAPI surface.

## Test/Build Signals
- Successful `make ARCH=sh` compilation depends on these assignments resolving to real objects and headers.
- Link failures or missing exported headers are the immediate build-time signal when this metadata drifts.
