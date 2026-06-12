# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_flash.h

## Purpose
This header is the small flash-registration contract for BCM63xx. It identifies the supported flash media classes and declares the platform registration entry point.

## Important APIs/Data Structures
There are no structs. The interface is the anonymous enum of flash types (`PARALLEL`, `SERIAL`, `NAND`) and `bcm63xx_flash_register()`.

## Control Flow
Board or machine setup code determines the installed flash type and calls `bcm63xx_flash_register()` to instantiate the corresponding flash support path.

## Dependencies
The header is self-contained and depends on implementation code to discover the actual flash type and perform device registration.

## Integration Points
It integrates with board setup, NVRAM/boot media policy, and the MTD subsystem. It likely works in concert with chip-select and CPU/MMIO helpers elsewhere in the BCM63xx machine layer.

## Risks
The enum is intentionally simple, so any finer-grained distinctions must live outside this header. If board detection misclassifies the flash medium, the registration path will be wrong despite clean compilation.

## Test/Build Signals
Build validation is minimal. Runtime signals are successful flash probe and correct exposure of the boot medium type expected by the board.
