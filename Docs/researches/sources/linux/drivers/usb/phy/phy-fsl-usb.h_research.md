# Research: sources/linux/drivers/usb/phy/phy-fsl-usb.h

## Purpose
This header defines Freescale USB controller register bits, OTG timing constants, register layout structures, timer state, and OTG driver state used by `phy-fsl-usb.c`.

## Important APIs/Data Structures
Important structures are `struct usb_dr_mmap` for controller MMIO layout, `struct fsl_otg_timer` for software OTG timers, `struct fsl_otg` for PHY/FSM/IRQ/work state, and `struct fsl_otg_config`. It declares `fsl_otg_add_timer()`, `fsl_otg_del_timer()`, and `fsl_otg_pulse_vbus()`. Macros cover USBCMD, USBSTS, PORTSC, OTGSC, USBMODE, timing values, and interrupt masks.

## Control Flow
The header has one inline allocator-like helper, `otg_timer_initializer()`, that allocates and initializes an `fsl_otg_timer`. Most control flow is encoded as constants used by the C file to configure registers and FSM timeouts.

## Dependencies
It depends on `linux/usb/otg-fsm.h`, `linux/usb/otg.h`, MMIO types, and ioctl-related types. The C implementation also relies on Freescale platform data not declared here.

## Integration Points
The `usb_dr_mmap` structure is cast over mapped controller registers in `usb_otg_start()`. Timer constants and callback declarations are used by the OTG FSM adapter. Register bit macros are shared across role control, interrupt handling, and PHY mode setup.

## Risks
The register layout must match hardware exactly; field or offset mistakes affect controller operation directly. The timer initializer allocates memory without initializing the list head, relying on later list operations to set links safely.

## Test/Build Signals
Build signal is inclusion by `phy-fsl-usb.c`. Runtime validation comes from correct reset, register programming, OTGSC interrupt decoding, and timer-driven SRP/HNP behavior.
