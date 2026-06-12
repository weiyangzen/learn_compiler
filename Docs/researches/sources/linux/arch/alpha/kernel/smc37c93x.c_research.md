# Research: sources/linux/arch/alpha/kernel/smc37c93x.c

## Purpose
This file initializes the SMC FDC37C93x Super I/O chip used on some Alpha systems such as PC164/LX164-class boards. It performs a small amount of board-specific legacy peripheral enablement outside the generic device model.

## Important APIs/Data Structures
The public entry point is `SMC93x_Init()`. Supporting helpers are `SMCConfigState()` and `SMCRunState()` for entering and leaving configuration mode, `SMCDetectUltraIO()` for probing the chip at possible config addresses, `SMCEnableDevice()` for generic logical-device activation, and specialized helpers `SMCEnableKYBD()` and `SMCEnableFDC()`.

The implementation uses simple register-offset constants rather than a structured register map. Device numbers like `SER1`, `SER2`, `PARP`, `KYBD`, and `FDC` encode the chip’s logical device selection.

## Control Flow
`SMC93x_Init()` saves interrupt state, probes for the controller at `0x3f0` and `0x370`, and if found enables a fixed set of devices in order: serial port 1, serial port 2, parallel port, keyboard/mouse, and floppy. Each enable helper selects the logical device, writes base address and IRQ selection registers, and sets the `ACTIVATE` bit.

`SMCEnableFDC()` additionally tweaks the floppy mode register to enable burst mode and assigns a DMA channel. Once programming is complete, `SMCRunState()` exits configuration mode and interrupts are restored.

## Dependencies
The file depends on legacy port IO, Alpha firmware boot context, delay helpers, and local interrupt save/restore. It does not use a standard platform-driver binding model.

## Integration Points
Board files, notably the Cabriolet/PC164 family support, call `SMC93x_Init()` during PCI/platform initialization. The resources programmed here must line up with later ISA/legacy drivers that expect COM, parallel, keyboard, and floppy devices at standard addresses.

## Risks
This is tightly board-specific register programming with little abstraction. Incorrect probing or activation values can break console or input devices very early in boot. Because the file assumes fixed standard IO resources, it is not portable beyond the boards it was written for.

## Test/Build Signals
Runtime evidence is straightforward: serial ports, keyboard controller, and floppy hardware should appear and function on affected systems after board init. The main build signal is successful linkage of `SMC93x_Init()` into board-specific machine-vector initialization code.
