# Research: sources/linux/arch/mips/ath25/Makefile

## Purpose
This Makefile defines the ath25 architecture object layout, including mandatory boot/device glue, optional early printk support, and conditional SoC-specific implementation files.

## Important APIs/Data Structures
- `obj-y += board.o prom.o devices.o` always links the common ath25 boot path.
- `obj-$(CONFIG_EARLY_PRINTK) += early_printk.o` enables the early console helper.
- `obj-$(CONFIG_SOC_AR5312) += ar5312.o` and `obj-$(CONFIG_SOC_AR2315) += ar2315.o` pull in the respective SoC backends.

## Control Flow
The file only participates in Kbuild selection. Chosen config symbols determine which SoC backends and debug support are linked into the kernel.

## Dependencies
- Kbuild and the configuration symbols declared in `Kconfig`.

## Integration Points
This is the build-time integration point for the ath25 directory. Missing objects here would disconnect the generic ath25 boot glue from the hardware-specific implementations.

## Risks
- Misconfigured conditional objects can create link failures or, worse, silently omit support for one SoC family.

## Test/Build Signals
- Successful ath25 linkage under different combinations of `SOC_AR5312`, `SOC_AR2315`, and `EARLY_PRINTK`.
