# Research: sources/linux/drivers/usb/musb/mpfs.c

## Purpose
This file is the Microchip PolarFire SoC MUSB glue layer. It defines MPFS endpoint FIFO layout, creates a `musb-hdrc` child, manages a clock and generic USB PHY, supplies VBUS and OTG polling behavior, and adapts the generic MUSB interrupt path.

## Important APIs and Data Structures
`struct mpfs_glue` stores the parent device, child MUSB platform device, generic PHY device, and clock. `mpfs_ops` provides init/exit, optional Inventra DMA, optional idle polling, and VBUS control. `mpfs_musb_hdrc_config` defines 8 endpoints, 12 RAM bits, dynamic FIFO support, and an MPFS-specific FIFO table including a large RX endpoint.

## Control Flow
Probe allocates the glue and child `musb-hdrc` device, enables the clock, sets a 39-bit coherent DMA mask, builds platform data from `dr_mode` and `microchip,ext-vbus-drv`, registers a generic USB PHY, attaches resources/data, and registers the child. MUSB init obtains the USB2 transceiver, sets up the OTG polling timer, marks dynamic FIFO, installs the MPFS IRQ handler, and turns VBUS/session on. The IRQ handler reads core interrupt registers, acknowledges them by writing back the values, delegates to `musb_interrupt()`, and schedules polling while in B_IDLE.

## Dependencies
The file depends on clocks, platform device APIs, device properties, generic USB PHY registration, DMA mapping, MUSB core and DMA abstractions, and optional Inventra DMA.

## Integration Points
It registers as `mpfs-musb` for `microchip,mpfs-musb` and creates `musb-hdrc`. `mpfs_musb_set_vbus()` directly updates MUSB OTG state, host/device mode flags, and `MUSB_DEVCTL_SESSION`, which the generic core uses for host/peripheral behavior and runtime PM.

## Risks
OTG-critical status changes are polled because hardware does not expose all transceiver events. The remove path unregisters the generic PHY using the parent device pointer rather than the stored `glue->phy` member, which is a point to verify during maintenance. Clock and PHY cleanup share multiple failure labels, so partial probe failures need coverage. Forced VBUS on init may be inappropriate if board wiring or mode data is wrong.

## Test and Build Signals
Build signals include `CONFIG_USB_MUSB_POLARFIRE_SOC`, `NOP_USB_XCEIV`, and optional Inventra DMA. Runtime signals include child registration, successful clock enable, generic USB PHY registration, correct defaulting to OTG when `dr_mode` is absent, interrupt dispatch through `musb_interrupt()`, and polling-driven ID/VBUS transitions.
