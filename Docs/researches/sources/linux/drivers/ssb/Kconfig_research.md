# Research: sources/linux/drivers/ssb/Kconfig

## Purpose
This file defines the Kconfig surface for the Sonics Silicon Backplane subsystem. It controls whether the SSB core, host transports, embedded support, and built-in core drivers are available.

## Important APIs/Data Structures
The key symbols are `SSB`, `SSB_SPROM`, `SSB_BLOCKIO`, `SSB_PCIHOST`, `SSB_B43_PCI_BRIDGE`, `SSB_PCMCIAHOST`, `SSB_SDIOHOST`, `SSB_HOST_SOC`, `SSB_DRIVER_PCICORE`, `SSB_PCICORE_HOSTMODE`, `SSB_DRIVER_MIPS`, `SSB_SFLASH`, `SSB_EMBEDDED`, `SSB_DRIVER_EXTIF`, `SSB_DRIVER_GIGE`, and `SSB_DRIVER_GPIO`.

## Control Flow
Configuration starts with `SSB_POSSIBLE`, which requires I/O memory and DMA. `menuconfig SSB` gates all subordinate options. Host support is enabled only when matching kernel subsystems can support SSB as built-in or module-compatible code. Embedded options derive from MIPS core support, and core drivers select or depend on supporting features such as serial, serial flash, PCI host mode, GPIOLIB, or IRQ domains.

## Dependencies
The file depends on global kernel symbols such as `HAS_IOMEM`, `HAS_DMA`, `PCI`, `PCI_DRIVERS_LEGACY`, `MIPS`, `PCMCIA`, `MMC`, `BCM47XX_NVRAM`, and `GPIOLIB`.

## Integration Points
The selected symbols feed `drivers/ssb/Makefile` and determine which files are compiled into `ssb.o`. They also determine which exported SSB APIs are actually backed by compiled code and which host registration paths are available to PCI, PCMCIA, SDIO, or SoC platforms.

## Risks
Incorrect dependency changes can create impossible module combinations, especially where host code must be built-in with `SSB` or where MIPS-only embedded code is assumed. Enabling `SSB_DRIVER_GPIO` without embedded IRQ support changes GPIO behavior because IRQ domains are selected only for `SSB_EMBEDDED`.

## Test/Build Signals
Build matrix coverage should include `SSB=n`, SSB as module with PCI host support, built-in embedded MIPS with PCI core host mode, PCMCIA and SDIO host combinations, and GPIO enabled with and without embedded IRQ support. Kconfig checks should confirm no unmet dependency warnings and no references to unbuilt helper symbols.
