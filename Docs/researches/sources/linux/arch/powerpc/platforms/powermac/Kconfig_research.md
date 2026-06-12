# Research: sources/linux/arch/powerpc/platforms/powermac/Kconfig

## Purpose
Defines kernel configuration support for Apple PowerMac systems across 32-bit and 64-bit variants, plus optional support for powersurge SMP upgrade cards. It establishes the baseline architectural features expected by the PowerMac platform code.

## Important APIs/Data Structures
The major symbols are `PPC_PMAC`, `PPC_PMAC64`, and `PPC_PMAC32_PSURGE`. They select features such as `MPIC`, forced PCI, PPC32 indirect PCI or PPC64 U3 DART support, generic timebase sync, PPC970 nap, and optional muxed IPI plus no-map IRQ domains for powersurge cards.

## Control Flow
Kconfig exposes the main PowerMac option, automatically enables subfeatures suitable for PPC32 or PPC64, and only reveals powersurge support under the expert/SMP/PPC32 subset. These symbols determine which PowerMac source files and lower-level architecture helpers can be compiled together.

## Dependencies
Depends on Book3S PowerPC and big-endian CPUs, with extra gating for 64-bit and powersurge-specific options. The selections line up with PowerMac’s diverse interrupt, PCI, MMU, and power-management requirements.

## Integration Points
Feeds the PowerMac `Makefile` and the wider platform tree, including files like `bootx_init.c`, `backlight.c`, and machine-specific PCI/interrupt code. The `PPC_PMAC64` and powersurge options explain conditional behavior elsewhere in the architecture tree even when not visible in this subset.

## Risks
Because PowerMac spans multiple generations, the Kconfig selections encode a lot of implicit compatibility knowledge; changing them can break only one hardware era while leaving others intact. Default `y` also means PowerMac remains a broad baseline for many PowerPC builds.

## Test/Build Signals
Key signals are successful Kconfig exposure across 32-bit and 64-bit builds and clean linkage of the selected MPIC, PCI, MMU, and nap/timebase facilities. Board-level runtime confirmation comes from correct machine registration on both classic and newer PowerMac systems.
