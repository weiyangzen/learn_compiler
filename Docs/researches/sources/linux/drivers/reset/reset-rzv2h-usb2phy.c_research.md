# Research: sources/linux/drivers/reset/reset-rzv2h-usb2phy.c

## Purpose
Provides a single reset line for Renesas RZ/V2H(P) USB2PHY ports using fixed register write sequences. It also registers an auxiliary mux device named `vbenctl`.

## Important APIs/Data Structures
`struct rzv2h_usb2phy_reset_of_data` describes init, assert, and deassert `reg_sequence` arrays plus reset status location. `struct rzv2h_usb2phy_reset_priv` stores match data, regmap, device, and reset controller.

## Control Flow
Probe maps MMIO into a sleeping regmap, obtains a shared deasserted parent reset, enables runtime PM, writes the initialization sequence, registers a one-line reset controller with zero OF cells, then creates a devm auxiliary mux device. Assert and deassert issue the configured multi-register sequences. Status reads the reset register and checks the required status bits.

## Dependencies
Depends on auxiliary bus helpers, IDA allocation, regmap multi-register writes, platform MMIO, runtime PM, reset controls, and reset-controller core.

## Integration Points
The compatible `renesas,r9a09g057-usb2phy-reset` selects the RZ/V2H sequence data. The auxiliary child uses the platform driver name and `vbenctl` mux name.

## Risks
The fixed sequences encode hardware timing, including an 11 us assert delay; incorrect values can leave the PHY unusable. `regmap_read()` status errors are ignored in the implementation and would report based on an uninitialized local value if a read failed.

## Test/Build Signals
Build coverage needs auxiliary bus and regmap support. Runtime validation should check successful init sequence write, reset-controller registration, aux device creation, and correct status before and after assert/deassert.
