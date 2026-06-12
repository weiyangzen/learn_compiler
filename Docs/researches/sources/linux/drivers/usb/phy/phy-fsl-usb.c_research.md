# Research: sources/linux/drivers/usb/phy/phy-fsl-usb.c

## Purpose
This file implements the Freescale USB2 OTG transceiver driver and OTG finite-state-machine glue. It controls OTGSC/PORTSC registers, role switching, SRP/HNP operations, host/gadget start-stop callbacks, timers, and ID-pin interrupts.

## Important APIs/Data Structures
Global state includes `usb_dr_regs`, `fsl_otg_dev`, `active_timers`, and multiple `struct fsl_otg_timer *` instances. Main APIs include `fsl_otg_chrg_vbus()`, `fsl_otg_drv_vbus()`, `fsl_otg_loc_conn()`, `fsl_otg_start_pulse()`, `fsl_otg_start_host()`, `fsl_otg_start_gadget()`, `fsl_otg_isr()`, `usb_otg_start()`, and `fsl_otg_probe()`. `fsl_otg_ops` supplies callbacks to the generic OTG FSM.

## Control Flow
Probe requires platform data, configures global OTG state, registers a USB PHY, maps controller registers, initializes platform data, requests the shared IRQ, resets/stops the controller, configures USB mode and PHY interface, clears OTG status, records the initial ID state, and enables ID interrupts. ISR reads OTGSC, clears OTG interrupts, updates FSM ID/default-A state, and switches between host and gadget paths on ID change. SRP uses data-pulse and VBUS-pulse timers. Host/gadget registration callbacks store the controller objects and drive the OTG state machine.

## Dependencies
The file depends on `phy-fsl-usb.h`, `linux/usb/otg-fsm.h`, Freescale platform data, EHCI/FSL and gadget drivers for role start/stop, IRQs, MMIO, and optional PPC endian helpers.

## Integration Points
It registers the legacy USB2 PHY used by Freescale host and device controllers. It calls host PM callbacks and gadget suspend/resume hooks directly during role transitions. Platform data provides register setup, PHY mode, endian mode, and init/exit hooks.

## Risks
The driver uses global singleton state, busy-wait reset loops, and direct driver PM callback invocation. `fsl_otg_get_timer()` maps most enum values to `a_wait_vrise_tmr`, which looks suspicious locally and may affect FSM timeout behavior. Resource cleanup on some `usb_otg_start()` error paths is partial.

## Test/Build Signals
Build is gated by `CONFIG_FSL_USB2_OTG` with OTG FSM and PM dependencies. Runtime signals include successful PHY registration, IRQ request, ID-pin role switching, SRP/HNP behavior, and host/gadget suspend/resume transitions.
