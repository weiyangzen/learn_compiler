# Research: sources/linux/drivers/usb/musb/sunxi.c

## Purpose
`sunxi.c` is the Allwinner sunxi MUSB glue layer. It adapts the generic MUSB core to the sunxi register layout, clocks/resets/SRAM/PHY/extcon resources, no-DMA PIO behavior, role switching, VBUS power sequencing, and SoC-specific FIFO configuration.

## Important APIs/data structures
- `struct sunxi_musb_cfg` describes per-compatible hardware config: HDRC config, SRAM requirement, reset requirement, and missing CONFIGDATA behavior.
- `struct sunxi_glue` stores parent device, core MUSB pointer, child `musb-hdrc` device, clock, reset, PHY, generic USB PHY platform device, transceiver, desired PHY mode, flags, work item, extcon, and host notifier.
- `sunxi_musb_ops` supplies platform operations: indexed endpoint quirk, init/exit, enable/disable, offset helpers, custom read/write functions, null DMA create/destroy, set_mode, recover, set_vbus, and root reset squelch hooks.
- FIFO configs describe four- or five-endpoint variants with single 512-byte TX/RX FIFOs per endpoint plus EP0.
- A file-global `sunxi_musb` lets custom read/write functions translate generic offsets despite not receiving a `struct musb *`.

## Control flow
Probe parses `dr_mode`, selects host/peripheral/OTG mode and initial PHY mode, fetches compatible data, records SRAM/reset/configdata flags, gets clock/reset/extcon/PHY resources, registers a generic USB PHY, obtains the USB2 transceiver, then registers a child `musb-hdrc` platform device with the sunxi platform data and reused OF node.

`sunxi_musb_init()` stores the active MUSB pointer globally, assigns PHY/xceiv, claims SRAM when required, enables the clock, deasserts reset, forces PIO mode through `VEND0`, registers an extcon host notifier before `phy_init()`, initializes the PHY, installs `sunxi_musb_interrupt`, and prevents MUSB core runtime PM with `pm_runtime_get()`. Exit reverses these steps, cancels work, powers off PHY if needed, asserts reset, disables clock, and releases SRAM.

Role and PHY changes are deferred to `sunxi_musb_work()` because PHY operations can sleep. It processes pending host-mode changes by updating `DEVCTL.SESSION`, MUSB role macros, OTG state, and VBUS flag under `musb->lock`; then powers the PHY on/off to match VBUS and applies pending PHY mode changes.

`sunxi_musb_interrupt()` directly reads and write-clears sunxi interrupt registers, resets FADDR on peripheral reset, stores interrupt snapshots in `musb`, and calls generic `musb_interrupt()` under lock.

Custom `sunxi_musb_readb/writeb/readw/writew` translate generic MUSB offsets into sunxi offsets for common registers, indexed endpoint control registers at `mregs + 0x80`, FIFO control, bus-control multipoint registers, missing test mode, missing ULPI bus control, and synthesized CONFIGDATA for SoCs without the register.

`sunxi_musb_set_mode()` validates mode changes, requires dual-role port mode for dynamic switching, disconnects an enabled root port if needed, and schedules PHY mode update. `sunxi_musb_recover()` forces the current PHY mode to be reapplied to end a session. Root reset hooks toggle sun4i squelch detect around reset deassertion.

## Dependencies
This file depends on clocks, reset controls, extcon, generic and sun4i PHY APIs, generic USB PHY registration, OF USB mode parsing, sunxi SRAM claims, Linux platform device registration, and MUSB core/platform APIs.

## Integration points
The child `musb-hdrc` core uses `sunxi_musb_ops` for all register access and role operations. Extcon host events drive dynamic host-mode changes. The virtual hub calls set_vbus and root-reset hooks. Host/gadget transfer code indirectly depends on the offset and read/write translation for every CSR and interrupt register access.

## Risks
- The global `sunxi_musb` makes the custom accessors unsuitable for multiple simultaneous controllers.
- Custom offset translation is broad and logs errors on unknown offsets; any generic core access not covered here will fail at runtime.
- Runtime PM is intentionally disabled for the core, so power behavior differs from other platforms.
- Dynamic mode switching is allowed only in OTG mode and must not happen while a root port remains enabled.
- Missing CONFIGDATA is hardcoded to `0xde`, which must match the affected SoCs' capabilities.
- DMA ops deliberately return NULL, so performance and correctness depend on PIO transfer paths.

## Test/build signals
Build signals include compatible-table variants, host/gadget/dual-role conditional branches, and no-DMA MUSB builds. Runtime signals include child core registration, extcon-driven host/device switching, successful register access translation, enumeration on sun4i/sun6i/sun8i/suniv compatibles, root reset squelch behavior, and operation with synthesized CONFIGDATA on A33/H3/F1C100s-style variants.
