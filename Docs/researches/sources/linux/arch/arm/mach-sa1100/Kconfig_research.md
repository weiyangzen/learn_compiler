# Research: sources/linux/arch/arm/mach-sa1100/Kconfig

## Purpose
Kconfig fragment that exposes machine-selection symbols for mach-sa1100 and binds each board option to the kernel features that must be compiled alongside it.

## Important APIs/Data Structures
- config symbols: SA1100_ASSABET, ASSABET_NEPONSET, SA1100_COLLIE, SA1100_H3600, SA1100_JORNADA720, SA1100_JORNADA720_SSP, SA1100_SSP
- selected dependencies: ARCH_NO_SG_CHAIN, ARCH_MTD_XIP, CLKSRC_MMIO, CLKSRC_PXA, CPU_FREQ, CPU_SA1100, GPIOLIB, IRQ_DOMAIN, ISA, NEED_MACH_MEMORY_H

## Control Flow
Kconfig is declarative rather than imperative: the parser walks the symbols in file order, exposes prompts, applies dependency and `select` rules, and lets the final `.config` determine which board code becomes reachable.

## Dependencies
- Kconfig feature coupling: ARCH_NO_SG_CHAIN, ARCH_MTD_XIP, CLKSRC_MMIO, CLKSRC_PXA, CPU_FREQ, CPU_SA1100, GPIOLIB, IRQ_DOMAIN, ISA, NEED_MACH_MEMORY_H, ARM_SA1110_CPUFREQ, GPIO_REG

## Integration Points
- changes which machine objects and subsystems Kbuild can select for this architecture

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.
- Build-time changes may appear harmless but can remove entire machine implementations or PM objects from the image without immediate compiler errors.

## Test/Build Signals
- Primary signal is successful `make menuconfig` or defconfig processing for symbols such as SA1100_ASSABET, ASSABET_NEPONSET, SA1100_COLLIE, SA1100_H3600, SA1100_JORNADA720, SA1100_JORNADA720_SSP.
- Misconfigurations surface as missing board options or link failures when required support objects are not selected.
