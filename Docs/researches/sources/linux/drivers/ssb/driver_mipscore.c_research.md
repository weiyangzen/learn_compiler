# Research: sources/linux/drivers/ssb/driver_mipscore.c

## Purpose
This file initializes and manages the SSB Broadcom MIPS core. It assigns IRQs to SSB cores, detects serial ports and flash, and computes CPU clock information for embedded Broadcom boards.

## Important APIs/Data Structures
Important data includes `ssb_pflash_dev`, `ssb_pflash_resource`, and flash partition probe metadata. Important APIs include `ssb_mips_irq()`, `ssb_cpu_clock()`, and `ssb_mipscore_init()`. Internal helpers manage `SSB_IPSFLAG` IRQ routing, serial initialization, and flash detection.

## Control Flow
`ssb_mipscore_init()` computes the bus period, initializes EXTIF or ChipCommon timing, walks all SSB cores to assign available IRQ lines, dumps IRQ routing for debug, initializes serial ports through EXTIF or ChipCommon, and detects serial or parallel flash. Flash detection uses ChipCommon capabilities when available, falls back to a 4 MiB parallel flash window without ChipCommon, initializes BCM47xx NVRAM from flash memory when configured, and fills platform flash resources.

## Dependencies
The file depends on SSB register accessors, MIPS-oriented IRQ routing registers, ChipCommon, EXTIF, serial, MTD physmap, optional BCM47xx NVRAM, and serial flash support from `driver_chipcommon_sflash.c`.

## Integration Points
`main.c` calls `ssb_mipscore_init()` during bus registration and later registers prepared flash platform devices. `embedded.c`, `driver_gige.c`, `driver_gpio.c`, and PCI-core host-mode paths use `ssb_mips_irq()` to map devices onto Linux IRQs.

## Risks
IRQ assignment is hardware- and board-specific, and reassignment can recursively move an existing device to shared IRQ 0. Unsupported IRQ flags return sentinel values that must be interpreted correctly. Flash detection depends on ChipCommon capability bits and can expose wrong windows if bus width or flash type is misread. CPU clock calculation falls back to defaults when clock data is unavailable.

## Test/Build Signals
Build with `CONFIG_SSB_DRIVER_MIPS`; flash and serial paths require `CONFIG_SSB_SFLASH`, `CONFIG_SSB_SERIAL`, and MTD support. Runtime validation should cover IRQ assignment for PCI, Ethernet, 802.11, USB, EXTIF, and GigE cores, serial port enumeration, serial and parallel flash platform data, BCM47xx NVRAM initialization, and CPU clock reporting.
