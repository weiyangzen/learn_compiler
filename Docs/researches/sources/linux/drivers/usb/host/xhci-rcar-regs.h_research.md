# Research: sources/linux/drivers/usb/host/xhci-rcar-regs.h

## Purpose

`xhci-rcar-regs.h` defines register offsets and programmed values for Renesas R-Car USB3 xHCI controller setup and firmware download.

## Important APIs/Data Structures

- `RCAR_USB3_AXH_STA`, `RCAR_USB3_INT_ENA`, `RCAR_USB3_DL_CTRL`, and `RCAR_USB3_FW_DATA0` identify status, interrupt, download-control, and firmware data registers.
- `RCAR_USB3_LCLK`, `RCAR_USB3_CONF1/2/3`, `RCAR_USB3_RX_POL`, and `RCAR_USB3_TX_POL` are Gen2 setup registers.
- `RCAR_USB3_AXH_STA_PLL_ACTIVE_MASK` combines PLL-active bits that must be set before firmware load.
- `RCAR_USB3_INT_ENA_VAL`, `RCAR_USB3_DL_CTRL_ENABLE`, `RCAR_USB3_DL_CTRL_FW_SUCCESS`, and `RCAR_USB3_DL_CTRL_FW_SET_DATA0` drive firmware/interrupt control.

## Control Flow

The header itself has no execution. `xhci-rcar.c` uses these constants to wait for PLL lock, download firmware dwords, enable controller interrupts, and apply Gen2-specific configuration/polarity values.

## Dependencies

It uses `BIT()` for polarity constants, relying on including context to provide the macro. It is tightly coupled to R-Car register layout.

## Integration Points

The constants are consumed by R-Car platform callbacks installed into `xhci_plat_priv`. They bridge generic platform xHCI setup with the Renesas-specific firmware and register initialization sequence.

## Risks

The hard-coded values are SoC-specific. Using Gen2 configuration values on the wrong compatible or changing offsets incorrectly could prevent PLL lock, firmware load, interrupts, or USB3 link operation.

## Test/Build Signals

Compilation through `xhci-rcar.c` verifies macro availability. Runtime signals are successful PLL polling, firmware success bit assertion, and functioning R-Car USB3 interrupts/ports.
