# Research: sources/linux/drivers/phy/cadence/phy-cadence-salvo.c

## Purpose
This file implements the Cadence Salvo legacy USB2/USB3 PHY driver for NXP platforms. It writes a fixed USB3 bring-up sequence, applies USB2 tuning such as disconnect threshold and TXVALID gating, manages an optional PHY clock, and provides mode-dependent USB device session-valid programming.

## Important APIs/data structures
`struct cdns_salvo_phy` stores the generic PHY, optional clock, mapped base, SoC data, and selected USB2 disconnect threshold. `struct cdns_salvo_data` describes register stride and the init sequence table. `struct cdns_reg_pairs` represents value/register pairs, and `cdns_nxp_sequence_pair[]` is the long NXP/Cadence initialization sequence. The PHY ops are `cdns_salvo_phy_init()`, `cdns_salvo_phy_power_on()`, `cdns_salvo_phy_power_off()`, and `cdns_salvo_set_mode()`.

## Control flow
Probe reads match data for `nxp,salvo-phy`, gets optional `salvo_phy_clk`, reads `cdns,usb2-disconnect-threshold-microvolt` with a 575 mV default, maps the MMIO resource, creates one PHY, attaches driver data, and registers an OF provider. Init enables the clock, writes every USB3 sequence pair at `USB3_PHY_OFFSET`, enables slow receiver detect, programs USB2 TXVALID gate behavior, writes USB2 AFE tuning, applies the selected disconnect threshold, delays briefly, and disables the clock. Power-on and power-off simply enable and disable the same clock. Set-mode writes USB2 B-session valid bits for NXP data when the mode is `PHY_MODE_USB_DEVICE`, otherwise it clears the session-valid state.

## Dependencies
The file depends on MMIO access, generic PHY, platform resources, optional clocks, devicetree matching/properties, delays, and bitfield helpers. It assumes the Salvo register layout with USB3 at offset 0 and USB2 at offset `0x38000`, using a register offset shift supplied by match data.

## Integration points
The compatible string is `nxp,salvo-phy`, and consumers use `of_phy_simple_xlate`. USB controller drivers integrate through generic PHY init, power, and mode callbacks. `CONFIG_PHY_CADENCE_SALVO` controls compilation through the Cadence PHY Makefile.

## Risks
The fixed initialization sequence is platform-specific and opaque; an incorrect sequence or register stride can misconfigure many analog parameters. In `cdns_salvo_phy_init()`, the disconnect threshold write assigns `FIELD_PREP(...)` to `value` after clearing the mask, which discards unrelated bits in `UTMI_AFE_RX_REG0`. Clock enable during init is temporary, so consumers must still call power-on before active use. Only the NXP match data path receives device-mode B-session handling.

## Test/build signals
Build signals include successful compilation with `CONFIG_PHY_CADENCE_SALVO`. Runtime signals include probe success with or without `salvo_phy_clk`, correct selection of disconnect threshold from devicetree, successful PHY init sequence completion, clock activity across power-on/off, and USB host/device enumeration with mode switching reflected in `UTMI_AFE_BC_REG4`.
