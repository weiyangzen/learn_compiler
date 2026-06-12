# Research: sources/linux/drivers/net/phy/cortina.c

## Purpose

This file supports the Cortina CS4340 10G Ethernet PHY/CDR. It verifies the chip identity through Clause 45 reads and reports fixed 10G link state based on a GPIO interrupt/status register bit indicating EDC convergence.

## Important APIs/Data Structures

- `PHY_ID_CS4340` is the expected chip ID.
- `cortina_read_reg()` performs direct Clause 45 bus reads on device 0.
- `cortina_probe()` reads `VILLA_GLOBAL_CHIP_ID_LSB` and `VILLA_GLOBAL_CHIP_ID_MSB` and compares the combined value with the matched driver ID.
- `cortina_read_status()` reads `VILLA_GLOBAL_GPIO_1_INTS` and maps bit `0x8` to 10G full-duplex link up.

## Control Flow

- Probe validates that the binding and physical chip agree; mismatches return `-ENODEV`.
- Autonegotiation is delegated to `gen10g_config_aneg`.
- Status read checks the GPIO interrupt/status register. When the EDC-converged bit is set, speed is set to 10G, duplex to full, and link to up; otherwise only link is cleared.
- The single `phy_driver` entry exposes `PHY_10GBIT_FEATURES` and the custom probe/status callbacks.

## Dependencies

- Linux phylib and module support.
- Clause 45 MDIO bus operations via `mdiobus_c45_read()`.

## Integration Points

- Matched through the MDIO table and `module_phy_driver()`.
- MAC drivers consume the fixed 10G full-duplex status through phylib.
- Device-tree or platform enumeration must bind the correct PHY ID because probe enforces the register-level ID match.

## Risks

- Link state is based on one vendor status bit; if the bit is latched or board-specific, link reporting can diverge from actual PCS state.
- Register reads use device address 0 directly; any future CS4340 variant using a different C45 device layout would need a different accessor.
- The driver is minimal and lacks custom interrupt, suspend, or diagnostics support.

## Test/Build Signals

- Build signal: compile with phylib and Clause 45 bus helpers.
- Probe signal: correct chip ID registers should produce `PHY_ID_CS4340`; mismatch should log an error and fail.
- Link signal: toggling the EDC-converged bit should switch phylib link state between down and 10G full-duplex up.
