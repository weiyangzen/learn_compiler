# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_spi.h

## Purpose
This header exposes the registration hook for the standard BCM63xx SPI controller.

## Important APIs/Data Structures
The only API is `bcm63xx_spi_register()`.

## Control Flow
Board or machine setup calls this function to register the SPI controller when the active BCM63xx CPU exposes the standard SPI block.

## Dependencies
The header includes `linux/types.h`, `bcm63xx_io.h`, and `bcm63xx_regs.h`, signaling that the implementation relies on the BCM63xx register/address abstractions.

## Integration Points
It integrates board setup with the core SPI driver and sits alongside `bcm63xx_dev_hsspi.h` for the alternative high-speed controller.

## Risks
The interface does not encode capability or board policy, so the implementation must reject unsupported CPUs or duplicate registration attempts.

## Test/Build Signals
Build validation includes successful inclusion of BCM63xx IO/register headers. Runtime signals are controller registration and successful probe on supported hardware.
