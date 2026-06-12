# Research: sources/linux/drivers/usb/musb/da8xx.c

## Purpose
This file is the TI DA8xx/OMAP-L1x MUSB glue layer. It adapts the generic `musb-hdrc` core to DA8xx wrapper registers, clock and PHY control, interrupt shadow registers, VBUS/ID polling quirks, optional CPPI41 DMA, and platform-device creation.

## Important APIs and Data Structures
`struct da8xx_glue` stores the parent device, child MUSB device, generic USB PHY device, clock, and PHY. `da8xx_ops` supplies `struct musb_platform_ops` callbacks for init/exit, enable/disable, mode setting, optional DMA, idle polling, babble recovery, and VBUS setting. The DA8xx config fixes 5 endpoints, 10 RAM bits, multipoint support, and FIFO mode 2.

## Control Flow
Probe allocates glue, obtains the clock and PHY, creates platform data from device tree when present, registers a generic USB PHY, populates child devices, and registers a `musb-hdrc` child with inherited resources. MUSB core initialization later calls `da8xx_musb_init()`, which offsets Mentor registers by `DA8XX_MENTOR_CORE_OFFSET`, enables the clock, validates the revision register, obtains the USB2 transceiver, resets the controller, powers the PHY, and installs the DA8xx IRQ handler. The IRQ handler reads and clears DA8xx wrapper interrupt status, maps it into `musb->int_usb`, `int_tx`, and `int_rx`, handles DRVVBUS/VBUS-error policy, calls `musb_interrupt()`, and writes EOI.

## Dependencies
The file depends on clocks, platform devices, OF population, generic and controller PHY APIs, DMA mapping, regulator current limits for VBUS power reporting, and MUSB core interfaces. CPPI41 DMA integration is conditional on `CONFIG_USB_TI_CPPI41_DMA`.

## Integration Points
It registers as `musb-da8xx` and creates a `musb-hdrc` child. `da8xx_ops` is consumed by `musb_core.c`; its ISR feeds the generic interrupt engine. Optional DMA wraps `cppi41_dma_controller_create()` to add DA8xx-specific EOI handling. The mode callback maps MUSB host/peripheral/OTG modes onto generic PHY modes.

## Risks
DA8xx does not expose all OTG status changes directly, so polling and DRVVBUS heuristics are required for ID/VBUS transitions. The IRQ path must use wrapper interrupt registers and EOI instead of normal Mentor interrupt management. The `mregs` offset adjustment is essential; wrong resources or offset assumptions would target wrapper registers as core registers. PHY, clock, and generic USB PHY cleanup ordering matters on probe failure and remove.

## Test and Build Signals
Build signals include `CONFIG_USB_MUSB_DA8XX` compiling with `PHY_DA8XX_USB` and optional CPPI41 support. Runtime signals include nonzero DA8xx revision read, successful child `musb-hdrc` registration, working mode changes through `phy_set_mode()`, IRQ logs showing mapped wrapper status, stable VBUS polling during connect/disconnect, and suspend/resume clock and PHY power transitions.
