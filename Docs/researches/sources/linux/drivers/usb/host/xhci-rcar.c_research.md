# Research: sources/linux/drivers/usb/host/xhci-rcar.c

## Purpose

`xhci-rcar.c` is the Renesas R-Car and RZ platform wrapper for generic xHCI platform support. It loads R-Car firmware, programs Renesas-specific registers, defines RZ/V2M and RZ/G3E callbacks, and delegates common HCD setup to `xhci_plat_probe()`.

## Important APIs/Data Structures

- `xhci_rcar_download_firmware()` requests and writes R-Car firmware into controller registers.
- `xhci_rcar_wait_for_pll_active()` gates firmware loading on PLL status.
- `xhci_rcar_init_quirk()`, `xhci_rcar_start()`, and `xhci_rcar_resume_quirk()` are R-Car lifecycle callbacks.
- `xhci_rzg3e_start()`, `xhci_rzg3e_suspend()`, `xhci_rzg3e_resume()`, and `xhci_rzg3e_post_resume()` are RZ/G3E-specific callbacks.
- `xhci_plat_renesas_*` constants populate `struct xhci_plat_priv` with firmware names, quirks, and callbacks.
- `usb_xhci_of_match` maps Renesas compatible strings to those private descriptors.

## Control Flow

Probe obtains match data and calls `xhci_plat_probe()`. During generic platform setup, the R-Car init callback waits for PLL-active bits and downloads firmware unless already successful. Start enables Renesas interrupt bits and, for Gen2, writes LCLK/configuration/polarity registers. Resume can redownload firmware and restart the controller. RZ/G3E uses reset assertion/deassertion around suspend/resume and writes PIPE status/control defaults plus interrupt enables after resume.

## Dependencies

The file depends on firmware loading, MMIO polling, OF matching, platform driver APIs, USB PHY/reset includes, generic xHCI and platform xHCI APIs, R-Car/RZ register headers, and RZ/V2M helper declarations.

## Integration Points

The driver registers `xhci-renesas-hcd` and reuses `xhci_plat_remove`, `xhci_plat_pm_ops`, and `usb_hcd_platform_shutdown`. R-Car firmware files are declared with `MODULE_FIRMWARE`. RZ/V2M callbacks are implemented in `xhci-rzv2m.c` and referenced through match data.

## Risks

Firmware names differ by generation and are not interchangeable. Firmware download uses atomic polling and byte packing from firmware data; timeout or missing firmware fails probe/resume. RZ/G3E reset and clock quirks are ordered with generic platform PM, so mismatches can leave clocks disabled or reset asserted. The `XHCI_NO_64BIT_SUPPORT` quirk compensates for misleading capability bits; dropping it can break DMA masks.

## Test/Build Signals

Build with Renesas xHCI platform support validates callback references and firmware declarations. Runtime signals include successful firmware request/download, PLL active before init, interrupts enabled, RZ/G3E resume reset deassertion, and correct USB2/USB3 enumeration across suspend/resume.
