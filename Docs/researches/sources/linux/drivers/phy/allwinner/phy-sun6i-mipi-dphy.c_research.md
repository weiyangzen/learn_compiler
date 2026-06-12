# Research: sources/linux/drivers/phy/allwinner/phy-sun6i-mipi-dphy.c

## Purpose

This file implements the Allwinner sun6i/A31 and sun50i/A100 MIPI D-PHY driver. It supports TX mode for DSI-style output and, on supported variants, RX mode for CSI-style input, using generic MIPI D-PHY configuration validation and MMIO regmap programming.

## Important APIs/Data Structures

- `enum sun6i_dphy_direction` selects TX or RX operation.
- `struct sun6i_dphy_variant` provides variant hooks and whether RX is supported.
- `struct sun6i_dphy` stores clocks, regmap, reset, generic PHY, validated MIPI D-PHY config, variant, and direction.
- `sun6i_dphy_ops` exposes `.configure`, `.power_on`, `.power_off`, `.init`, and `.exit`.
- `sun6i_dphy_regmap_config` defines 32-bit register access through MMIO regmap.

## Control Flow

- `sun6i_dphy_probe()` gets match data, maps registers, creates a clocked MMIO regmap, obtains shared reset and `mod` clock, creates the PHY, reads optional `allwinner,direction`, validates RX support, and registers a simple OF PHY provider.
- `sun6i_dphy_configure()` validates and stores `phy_configure_opts_mipi_dphy`.
- `sun6i_dphy_init()` deasserts reset, enables the module clock, and takes an exclusive 150 MHz clock rate.
- `sun6i_dphy_power_on()` dispatches to TX or RX programming based on direction.
- TX programming writes digital timing registers, variant-specific analog/PLL setup, lane enables, and global enable. RX programming derives delay values from clock rates, sets hardcoded analog timings, enables selected data lanes, and enables the block.

## Dependencies

- Generic PHY and generic MIPI D-PHY helpers, regmap MMIO, clock framework, reset controller, OF platform device support, and MMIO mapping.
- Device tree compatibles `allwinner,sun6i-a31-mipi-dphy` and `allwinner,sun50i-a100-mipi-dphy`.
- Optional property `allwinner,direction` selects RX when set to `rx`.

## Integration Points

- Display and camera drivers consume the PHY through generic PHY APIs and pass MIPI D-PHY timing options through `.configure`.
- Variant hooks isolate A31 analog setup from A100 combo/PLL setup.
- The generic MIPI D-PHY helper validates lanes and timing before hardware programming.

## Risks

- Many timing and analog values are hardcoded from BSP behavior; mismatches can affect DSI/CSI signal stability.
- RX mode is variant-gated; accepting RX on unsupported hardware would program invalid paths.
- Exclusive clock-rate handling must be released in `.exit` or later consumers can be blocked from changing the clock.
- Power-off clears analog/global registers but does not reset all digital timing registers, relying on future power-on reprogramming.

## Test/Build Signals

- Build signal is successful compilation with `PHY_SUN6I_MIPI_DPHY`, `GENERIC_PHY_MIPI_DPHY`, and `REGMAP_MMIO`.
- Runtime signal is successful binding and simple OF PHY provider registration.
- TX tests should validate DSI panel bring-up at configured lane counts and symbol rates.
- RX tests on supported variants should validate CSI capture and lane enable behavior.
