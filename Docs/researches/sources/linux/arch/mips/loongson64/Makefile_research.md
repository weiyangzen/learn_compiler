# Research: sources/linux/arch/mips/loongson64/Makefile

## Purpose
- Defines which Loongson64 platform objects are linked for base support and optional features such as SMP, NUMA, suspend, HPET, quirks, CPUCFG emulation, and sysfs board info.

## Important APIs/Data Structures
- Core `obj-$(CONFIG_MACH_LOONGSON64)` entries include `cop2-ex.o`, `dma.o`, `setup.o`, `init.o`, `env.o`, `time.o`, and `reset.o`.
- Feature-gated lines add `smp.o`, `numa.o`, `hpet.o`, `pm.o`, `sleeper.o`, `vbios_quirk.o`, `cpucfg-emul.o`, and `boardinfo.o`.

## Control Flow
- Kbuild includes the base objects when the machine family is selected, then incrementally appends optional subsystems under feature configs.

## Dependencies
- Depends on Kconfig symbols such as `CONFIG_SMP`, `CONFIG_NUMA`, `CONFIG_SUSPEND`, and `CONFIG_CPU_LOONGSON3_CPUCFG_EMULATION`.

## Integration Points
- This makefile is the build-time map of the Loongson64 port, showing how common boot code expands into platform, timer, power, and SMP support.

## Risks
- An object missing from the gated lists can quietly remove a subsystem from the final kernel without affecting unrelated builds.

## Test/Build Signals
- Useful checks are config-specific link results and verifying that enabling each feature causes the expected object to compile.
