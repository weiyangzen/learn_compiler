# Research: sources/linux/drivers/usb/host/xhci-rzg3e-regs.h

## Purpose

`xhci-rzg3e-regs.h` defines the small set of RZ/G3E USB3 host register offsets and interrupt bits used by the Renesas platform wrapper.

## Important APIs/Data Structures

- `RZG3E_USB3_HOST_INTEN` is the interrupt-enable register offset.
- `RZG3E_USB3_HOST_U3P0PIPESC(x)` computes PIPE status/control register offsets for indexed PIPE settings.
- `RZG3E_USB3_HOST_INTEN_XHC`, `RZG3E_USB3_HOST_INTEN_HSE`, and `RZG3E_USB3_HOST_INTEN_ENA` define enabled interrupt sources.

## Control Flow

The header has no runtime control flow. `xhci-rcar.c` uses it in `xhci_rzg3e_start()` to write initial PIPE control values and enable xHCI/HSE interrupts.

## Dependencies

It relies on `BIT()` being available through including context and on the RZ/G3E USB3 host register layout.

## Integration Points

The constants are tied to the `renesas,r9a09g047-xhci` match data in `xhci-rcar.c`, where the RZ/G3E `plat_start` and resume callbacks use them.

## Risks

Incorrect PIPE indices or values can break link initialization. Interrupt enable bits are minimal; missing bits would suppress host or host-system-error events, while wrong bits could enable unsupported interrupts.

## Test/Build Signals

Compilation through `xhci-rcar.c` validates macro use. Runtime signals are successful RZ/G3E probe/resume and working host interrupt delivery after `xhci_rzg3e_start()`.
