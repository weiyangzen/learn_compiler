# Research: sources/linux/drivers/usb/host/xhci-rzv2m.h

## Purpose

`xhci-rzv2m.h` declares RZ/V2M xHCI platform callbacks and provides conditional fallbacks when RZ/V2M support is not built.

## Important APIs/Data Structures

- `xhci_rzv2m_start(struct usb_hcd *hcd)` enables RZ/V2M host interrupts when implemented.
- `xhci_rzv2m_init_quirk(struct usb_hcd *hcd)` performs RZ/V2M initialization when implemented.
- Inline fallback functions are compiled when `CONFIG_USB_XHCI_RZV2M` is disabled.

## Control Flow

The header only controls compile-time selection. With RZ/V2M support enabled, `xhci-rcar.c` links to real callbacks. Without it, start is a no-op and init returns `-EINVAL`, making accidental use visible as a probe failure rather than silent partial initialization.

## Dependencies

It depends on `CONFIG_USB_XHCI_RZV2M` and a visible `struct usb_hcd` declaration from including files.

## Integration Points

The Renesas platform wrapper includes this header so its match data can reference RZ/V2M lifecycle hooks. This keeps RZ/V2M-specific reset/interrupt code isolated from the broader R-Car/RZ platform file.

## Risks

If match data for RZ/V2M is built while the implementation is disabled, the fallback init returns `-EINVAL`, preventing probe. That is safer than silently missing hardware reset but requires Kconfig dependencies to match supported compatible strings.

## Test/Build Signals

Compile with RZ/V2M support both enabled and disabled to validate conditional declarations. Runtime validation is a successful `renesas,rzv2m-xhci` probe with real callbacks enabled.
