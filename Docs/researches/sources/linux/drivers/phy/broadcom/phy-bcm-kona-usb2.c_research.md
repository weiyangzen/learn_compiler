# Research: sources/linux/drivers/phy/broadcom/phy-bcm-kona-usb2.c

## Purpose
This driver exposes the Broadcom Kona USB2 PHY as a generic PHY and controls basic power and soft reset sequencing for the OTG/UTMI registers.

## Important APIs/Data Structures
`struct bcm_kona_usb` stores the MMIO register base. The PHY ops implement `.init`, `.power_on`, and `.power_off`. Key registers are `OTGCTL` for power/reset status and `P1CTL` for soft reset/non-driving state.

## Control Flow
Probe maps the register resource, creates a PHY, sets UTMI bus width to 8, stores private data, and registers a simple PHY provider. Init clears non-driving mode, toggles soft reset with a 2 ms assertion window, and returns. Power-on sets `PRST_N_SW` and `HRESET_N` and clears OTG status/line-state bits. Power-off clears the reset-enable bits.

## Dependencies
The driver depends on platform MMIO mapping, generic PHY, OF, and delay helpers. It uses direct `readl/writel`.

## Integration Points
The compatible string is `brcm,kona-usb2-phy`. USB controller drivers consume it through the generic PHY framework and observe an 8-bit UTMI bus width.

## Risks
The init reset sequence uses fixed timing and direct bit manipulation with no status polling. The driver has no clock or reset-control integration, so external platform setup must provide register access and clocks.

## Test/Build Signals
Runtime signals are successful probe, clean PHY init, USB2 enumeration, and correct power-on/off behavior across controller suspend/resume.
