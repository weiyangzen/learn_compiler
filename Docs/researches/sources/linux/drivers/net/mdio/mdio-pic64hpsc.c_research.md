# Research: sources/linux/drivers/net/mdio/mdio-pic64hpsc.c

## Purpose
Implements the Microchip PIC64-HPSC/HX MDIO controller for clause 22 PHY accesses.

## Important APIs/Data Structures
`struct pic64hpsc_mdio_dev` stores mapped registers. Bus callbacks are `pic64hpsc_mdio_c22_read` and `pic64hpsc_mdio_c22_write`, with prescaler setup in probe.

## Control Flow
Probe maps registers, configures bus callbacks and ID, enables the clock, reads optional `clock-frequency` defaulting to 2.5 MHz, computes/programs a prescaler, and registers OF PHYs using devm. Reads wait for trigger idle, issue a read frame, wait again, verify the READOK turnaround indication unless ignored, and return data. Writes wait for idle, program data, and trigger a write frame.

## Dependencies
Depends on OF MDIO, platform MMIO, clocks, bitfield helpers, iopoll, and PHYLIB.

## Integration Points
Matched by `microchip,pic64hpsc-mdio`. Firmware can use `broken-turn-around` to set `phy_ignore_ta_mask` through OF/fwnode MDIO paths.

## Risks
Prescaler values must fit an 8-bit field and cannot be zero. READOK is hardware-specific and inverse-ta based, so false failures are possible for unusual PHYs unless masked. Write does not wait for completion after triggering.

## Test/Build Signals
Build under `CONFIG_MDIO_PIC64HPSC`. Runtime signals include valid prescaler debug values, OF PHY discovery, read failures when READOK clears, and no trigger-bit timeouts.
