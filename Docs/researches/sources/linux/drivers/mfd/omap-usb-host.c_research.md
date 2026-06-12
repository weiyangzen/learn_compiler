# Research: sources/linux/drivers/mfd/omap-usb-host.c

## Purpose

This file is the TI OMAP USB host subsystem core for EHCI and OHCI controllers. It configures the UHH host wrapper, coordinates the companion USB TLL block, manages USB host clocks and runtime PM, and creates either device-tree child devices or legacy platform children for `ehci-omap` and `ohci-omap3`.

## Important APIs/Data Structures

- `struct usbhs_hcd_omap` stores per-device state: port count, per-port UTMI/HSIC clocks, shared OMAP4 clock parents, UHH register base, platform data, and detected USBHS revision.
- `usbhs_omap_platform_data` is consumed for `nports`, `port_mode[]`, and `single_ulpi_bypass`; DT boot fills it via `usbhs_omap_get_dt_pdata()`.
- `omap_usbhs_alloc_child()` and `omap_usbhs_alloc_children()` allocate legacy EHCI/OHCI platform devices with memory and IRQ resources.
- Runtime PM hooks `usbhs_runtime_resume()` and `usbhs_runtime_suspend()` enable or disable TLL state and per-port clocks.
- `omap_usbhs_rev1_hostconfig()` and `omap_usbhs_rev2_hostconfig()` encode revision-specific UHH hostconfig port-mode programming.

## Control Flow

- `usbhs_omap_probe()` obtains platform data or derives it from DT, maps UHH registers, initializes TLL via `omap_tll_init()`, enables runtime PM, reads `OMAP_UHH_REVISION`, and determines the active port count.
- Probe allocates clock arrays, initializes all optional clock pointers to error values, and branches between OMAP3 revision-1 clock handling and OMAP4+ clock-parent setup.
- After clock setup, `omap_usbhs_init()` temporarily resumes the device, reads `OMAP_UHH_HOSTCONFIG`, enables burst modes and app start clock, applies revision-specific port configuration, writes the register, then drops runtime PM.
- Child controller creation uses `of_platform_populate()` for DT nodes matching `ti,ehci-omap` and `ti,ohci-omap3`; non-DT paths create two platform devices manually.
- Removal disables runtime PM and depopulates DT children or unregisters legacy children.

## Dependencies

- Depends on kernel platform-device, clock, DMA mask, runtime PM, OF platform, and MMIO helpers.
- Uses `linux/platform_data/usb-omap.h` for port-mode enums and platform data.
- Includes local `omap-usb.h` for the exported TLL helper prototypes implemented by `omap-usb-tll.c`.
- Child drivers must bind to `ehci-omap`, `ohci-omap3`, or the equivalent DT compatibles.

## Integration Points

- Device tree binding properties `num-ports`, `portN-mode`, and `single-ulpi-bypass` directly control UHH/TLL programming.
- Runtime PM calls into `omap_tll_enable()` and `omap_tll_disable()` so host power transitions depend on the TLL platform driver having probed.
- Child EHCI/OHCI devices receive the same `usbhs_omap_platform_data`, letting controller drivers interpret the port modes consistently with the wrapper.
- The driver registers at `fs_initcall_sync()` so it comes after the TLL initcall but before EHCI/OHCI controller probes.

## Risks

- Clock setup is revision and port-mode sensitive; incorrect DT `portN-mode` strings can select the wrong ULPI/TLL/HSIC routing.
- OMAP4+ code assumes indexed port clocks and accesses port 0 and 1 clock parents, so inconsistent port counts or missing clocks can fail probe.
- Probe calls `omap_tll_init()` before knowing whether TLL is available; failure is not fatal, but later runtime PM paths still depend on TLL helper behavior.
- Legacy child allocation has manual unwind for EHCI before OHCI; resource name mismatches surface as probe failure.
- Runtime PM balancing is subtle because revision reading intentionally suspends before `omap->nports` is updated.

## Test/Build Signals

- Build signal: this file should compile with `CONFIG_MFD_OMAP_USB_HOST`-style MFD support and symbols from `omap-usb-tll.c`.
- Probe signal: logs include USB host revision detection and UHH hostconfig debug output when dynamic debugging is enabled.
- DT signal: invalid `portN-mode` or excessive `num-ports` should fail probe with warnings.
- Runtime signal: suspend/resume should enable and disable only the clocks required by TLL and HSIC port modes without clock imbalance warnings.
