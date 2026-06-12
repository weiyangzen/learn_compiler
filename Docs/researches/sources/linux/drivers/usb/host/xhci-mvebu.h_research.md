# Research: sources/linux/drivers/usb/host/xhci-mvebu.h

## Purpose

`xhci-mvebu.h` exposes the MVEBU MBus initialization quirk to generic xHCI platform glue while providing a no-op fallback when the MVEBU quirk is not built.

## Important APIs/Data Structures

- `struct usb_hcd` is forward-declared to avoid pulling in full USB HCD headers.
- `xhci_mvebu_mbus_init_quirk(struct usb_hcd *hcd)` is declared when `CONFIG_USB_XHCI_MVEBU` is enabled.
- A static inline no-op version returns success when the quirk is disabled.

## Control Flow

The header has conditional compilation only. Callers can unconditionally reference `xhci_mvebu_mbus_init_quirk`; the compiled behavior is either the real MBus programming function or a no-op that preserves generic platform probe flow.

## Dependencies

It depends on Kconfig symbol `CONFIG_USB_XHCI_MVEBU` and the USB HCD type. It is included by `xhci-plat.c` and implemented by `xhci-mvebu.c`.

## Integration Points

The header lets `xhci-plat.c` assign the Marvell `init_quirk` callback without wrapping the platform match data in duplicate preprocessor logic.

## Risks

If the fallback no-op is used on hardware that needs MBus windows, probe may succeed but transfers can fail later because the controller cannot reach DRAM. The header does not validate that the implementation is linked; the Kconfig selection must be correct.

## Test/Build Signals

Compile tests should cover both enabled and disabled `CONFIG_USB_XHCI_MVEBU`. Runtime validation is meaningful only with the real quirk built on MVEBU hardware.
