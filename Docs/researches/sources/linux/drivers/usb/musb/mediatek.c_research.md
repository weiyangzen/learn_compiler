# Research: sources/linux/drivers/usb/musb/mediatek.c

## Purpose
This file is the MediaTek MUSB glue layer. It manages clocks, PHY and generic USB PHY registration, role switching, MediaTek-specific interrupt aggregation, clear-on-write interrupt registers, toggle registers, endpoint bus-control offsets, optional Inventra DMA, and child `musb-hdrc` device creation.

## Important APIs and Data Structures
`struct mtk_glue` stores parent device state, child MUSB device, PHYs, three clocks, current PHY mode, current USB role, and role switch. `mtk_musb_ops` supplies init/exit, mode setting, toggle callbacks, clear-register callbacks, bus-control offset calculation, and optional no-IRQ Inventra DMA. `mtk_musb_hdrc_config` defines a dynamic FIFO layout for 8 endpoints and 11 RAM bits.

## Control Flow
Probe populates child devices, obtains clocks, derives mode from `dr_mode` and build-time role selections, obtains PHYs, registers a generic USB PHY, enables runtime PM and clocks, and registers a `musb-hdrc` child. MUSB init stores the active `struct musb`, sets PHY/transceiver pointers, enables toggle registers, optionally registers a userspace-controllable role switch for OTG, powers and modes the PHY, unmasks DMA interrupts, enables L1 interrupt bits, and installs the MediaTek ISR. The top-level ISR reads the L1 interrupt status/mask; core interrupt bits go through `generic_interrupt()`, and DMA bits go to the Inventra DMA IRQ handler.

## Dependencies
The file depends on clock bulk APIs, platform and OF helpers, generic PHY and USB PHY APIs, USB role switch, runtime PM, MUSB core and DMA interfaces, and optional `CONFIG_USB_INVENTRA_DMA`.

## Integration Points
It registers as `musb-mtk` for `mediatek,mtk-musb` and creates `musb-hdrc`. Role-switch operations call `mtk_otg_switch_set()`, which updates MUSB session bits, `MUSB_HST_MODE()`/`MUSB_DEV_MODE()`, PHY mode, and PHY power. Toggle callbacks integrate with host transfer scheduling through `musb->io.get_toggle` and `set_toggle`.

## Risks
`mtk_musb_exit()` unconditionally calls `mtk_otg_switch_exit()`, so non-OTG paths depend on the role switch pointer being safe for unregister or need careful review. Mode changes are rejected unless the port is OTG. Interrupt clearing relies on W1C behavior through custom `clearb`/`clearw` callbacks. Runtime PM and clock enable ordering must precede child registration and register access.

## Test and Build Signals
Build signals include `CONFIG_USB_MUSB_MEDIATEK`, `GENERIC_PHY`, `USB_ROLE_SWITCH`, and optional Inventra DMA. Runtime signals include successful three-clock enable, generic USB PHY registration, correct `dr_mode` handling, L1 interrupts dispatching TX/RX/USB/DMA sources, preserved data toggles through MediaTek toggle registers, and working role changes through `/sys/class/usb_role` when OTG is selected.
