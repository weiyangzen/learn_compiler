# Research: sources/linux/drivers/mfd/omap-usb.h

## Purpose

This small local header declares the OMAP USB TLL helper interface used by the OMAP USB host core. It is the compile-time bridge between `omap-usb-host.c` and `omap-usb-tll.c`.

## Important APIs/Data Structures

- `omap_tll_init(struct usbhs_omap_platform_data *pdata)` programs the TLL shared and per-channel configuration for the selected USB port modes.
- `omap_tll_enable(struct usbhs_omap_platform_data *pdata)` enables TLL channel clocks needed by the selected port modes.
- `omap_tll_disable(struct usbhs_omap_platform_data *pdata)` disables those channel clocks and releases the TLL runtime PM reference.
- The only data structure named here is `struct usbhs_omap_platform_data`, supplied by `<linux/platform_data/usb-omap.h>` in the including C files.

## Control Flow

- The header itself has no executable control flow.
- `omap-usb-host.c` includes it and calls `omap_tll_init()` during host probe before configuring UHH host registers.
- The host runtime PM callbacks call `omap_tll_enable()` on resume and `omap_tll_disable()` on suspend.
- `omap-usb-tll.c` includes the same header while defining and exporting the functions.

## Dependencies

- Depends on includers already having visibility of `struct usbhs_omap_platform_data`.
- Links the host wrapper and TLL driver at build/link time through exported GPL functions.
- The prototypes rely on the shared OMAP platform-data enum contract for interpreting port modes.

## Integration Points

- This is the only local public surface between the OMAP UHH host wrapper and USBTLL driver in this subset.
- The order implied by comments in the C files is that TLL registers first, then the USB host core initializes and invokes these helpers.
- Any child EHCI/OHCI behavior indirectly depends on this interface because their parent host wrapper uses it for TLL setup.

## Risks

- The header lacks include guards because it only contains three declarations, but repeated inclusion would still be harmless for prototypes.
- There is no stub implementation for builds without the TLL object; build configuration must compile/link the implementation when the host uses it.
- Error returns from these APIs are largely tolerated by the host driver, so interface failure can become a runtime hardware issue rather than a hard probe failure.

## Test/Build Signals

- Build signal: no implicit-function warnings should appear for `omap_tll_init`, `omap_tll_enable`, or `omap_tll_disable`.
- Link signal: the corresponding exported symbols must be provided by `omap-usb-tll.c`.
- Runtime signal: debug or error output from the TLL implementation is the visible evidence that calls through this header are active.
