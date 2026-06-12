# Research: sources/linux/drivers/net/fddi/skfp/h/skfbi.h

## Purpose
This header maps the SKFP PCI adapter register file and bit definitions. It names board control, PCI/VPD, timer, watchdog, RTM, BMU, descriptor, LED, DAS/bypass, and FORMAC access registers used by the board and MAC drivers.

## Important APIs/Data Structures
The header is macro-heavy and defines register offsets such as `B0_RAP`, `B0_CTRL`, `B0_DAS`, `B0_LED`, `B0_ISRC`, `B0_IMSK`, FORMAC shadow/status registers in bank 0, VPD/MAC/timer/watchdog/RTM registers in bank 2, RX BMU registers in bank 4, TX BMU registers in bank 5, and external register windows.

It also defines bit masks for control reset sequencing (`CTRL_*`), DAS/bypass state and commands (`DAS_AVAIL`, `DAS_BYP_ST`, `DAS_BYP_INS`, `DAS_BYP_RMV`), and LED commands plus aliases like `LED_GA_ON` and `LED_GA_OFF`.

## Control Flow
The header has no executable flow, but it defines the addresses and bits used by reset, interrupt, watchdog, bypass, timer, and descriptor-control sequences. `drvfbi.c` and `fplustm.c` perform ordered reads/writes through these macros.

## Dependencies
Most definitions are inside `#ifdef PCI`, so the PCI feature macro must be set. The header assumes lower-level address translation macros such as `ADDR()` and bus I/O helpers are supplied by target hardware/OS headers.

## Integration Points
`drvfbi.c` uses board control, DAS, LED, MAC address, PMD, watchdog, PCI status, and reset definitions. `fplustm.c` uses FORMAC status/mode aliases, BMU CSR addresses, watermarks, RTM registers, and descriptor-address registers. `skfbiinc.h` builds interrupt masks and assembly-friendly aliases on top of this header.

## Risks
Register offsets and bit meanings are hardware ABI. Wrong values can reset the card incorrectly, misprogram BMUs, or report the wrong physical configuration. Some definitions differ by adapter variant comments (Da Vinci/Monalisa), so code must preserve capability checks such as hardware revision and 64-bit detection. Write-one command bits for LEDs and bypass require correct transient writes rather than cached state assumptions.

## Test/Build Signals
Build with PCI SKFP enabled. Runtime checks should validate reset sequencing, MAC/VPD register reads, DAS/SAS detection, bypass insertion/removal, LED writes, watchdog and RTM timer control, BMU reset/watermark programming, and interrupt mask/source decoding.
