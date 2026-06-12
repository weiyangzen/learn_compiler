# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_pcmcia.h

## Purpose
This header defines the BCM63xx PCMCIA platform-data contract and registration hook. It allows board code to describe the GPIO used for card-ready signaling.

## Important APIs/Data Structures
The main data structure is `struct bcm63xx_pcmcia_platform_data` with `ready_gpio`. The callable API is `bcm63xx_pcmcia_register()`.

## Control Flow
Board code provides the platform data and calls the register function, after which the PCMCIA driver uses the ready GPIO as part of its socket state handling.

## Dependencies
The header is self-contained and depends on other BCM63xx GPIO and IO support in the implementation.

## Integration Points
It integrates PCMCIA board wiring with the BCM63xx socket driver and likely cooperates with chip-select and memory-window setup defined elsewhere.

## Risks
A wrong `ready_gpio` value will not be caught at compile time and would manifest as broken card detection or readiness handling.

## Test/Build Signals
Build signals are minimal. Runtime validation is correct PCMCIA registration and expected readiness/card-detect behavior through the configured GPIO.
