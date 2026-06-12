# Research: sources/linux/arch/mips/include/asm/sgi/seeq.h

## Purpose
This header provides the minimal platform-data contract for the SGI SEEQ Ethernet driver.

## Important APIs/Data Structures
It defines `struct sgiseeq_platform_data`, containing an `hpc3_regs` pointer, an IRQ number, and a six-byte MAC address buffer.

## Control Flow
There is no runtime logic in the header. Platform code fills a `sgiseeq_platform_data` instance and passes it to the SEEQ driver, which then uses the supplied HPC3 register block, interrupt line, and MAC address during probe and operation.

## Dependencies
Dependencies are `linux/if_ether.h` for `ETH_ALEN` and `asm/sgi/hpc3.h` for the HPC3 register type.

## Integration Points
This file is the handoff layer from SGI board setup to the SEEQ network driver, isolating the driver from hardcoded platform discovery logic.

## Risks
The risk is mostly in correctness of the supplied platform data. A wrong HPC3 pointer, IRQ, or MAC address would misconfigure the driver without any protection from this header.

## Test/Build Signals
Build signals are straightforward because the structure is small and type-checked. Runtime signals would include successful driver probe and correct Ethernet operation using the provided MAC and IRQ.
