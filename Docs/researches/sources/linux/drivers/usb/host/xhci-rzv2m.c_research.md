# Research: sources/linux/drivers/usb/host/xhci-rzv2m.c

## Purpose

`xhci-rzv2m.c` provides Renesas RZ/V2M-specific platform callbacks for generic xHCI platform setup.

## Important APIs/Data Structures

- `xhci_rzv2m_init_quirk()` resets the RZ/V2M USB3 dual-role block through `rzv2m_usb3drd_reset()`.
- `xhci_rzv2m_start()` enables xHCI and host-system-error interrupts through the RZ/V2M interrupt-enable register.
- `RZV2M_USB3_INTEN` and `RZV2M_USB3_INT_*` constants define the local register programming.

## Control Flow

During Renesas platform probe, `xhci-rcar.c` supplies these callbacks in `xhci_plat_renesas_rzv2m`. The generic platform setup calls `xhci_rzv2m_init_quirk()` before generic xHCI setup, causing the parent USB3 DRD block to reset into the required state. When the HCD starts, `xhci_rzv2m_start()` sets interrupt-enable bits before `xhci_run()` continues.

## Dependencies

The file depends on `linux/usb/rzv2m_usb3drd.h` for parent DRD reset control, generic xHCI and platform xHCI headers, and MMIO helpers. It assumes the parent device owns the DRD reset interface.

## Integration Points

`xhci-rcar.c` references these callbacks for the `renesas,rzv2m-xhci` compatible. The callbacks are compiled conditionally through declarations in `xhci-rzv2m.h`.

## Risks

The init quirk calls reset on `dev->parent`; an incorrect device hierarchy would reset the wrong object or fail to reset the required block. Interrupt enabling assumes `hcd->regs` maps the expected RZ/V2M USB3 host register block. The function does not poll for reset completion, relying on the DRD helper semantics.

## Test/Build Signals

Build requires `CONFIG_USB_XHCI_RZV2M` and the RZ/V2M USB3 DRD helper. Runtime signals include successful parent reset, interrupt enable register writes, and xHCI enumeration on RZ/V2M hardware.
