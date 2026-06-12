# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/Kconfig

## Purpose
This Kconfig file defines build-time options for the Sparx5 switch driver, optional DCB support, and LAN969x family support. It declares platform and subsystem dependencies and selects shared helper subsystems needed by the driver.

## Important APIs/Data Structures
- `config SPARX5_SWITCH` is the main tristate driver option.
- `config SPARX5_DCB` enables Data Center Bridging operations when both Sparx5 and kernel DCB support are present.
- `config LAN969X_SWITCH` enables LAN969x-specific objects under the Sparx5 driver and selects `PAGE_POOL`.

## Control Flow
Kconfig resolution starts with `SPARX5_SWITCH`. If enabled, the driver requires switchdev, I/O memory, device tree, one of the Sparx5/LAN969x architectures or `COMPILE_TEST`, optional PTP clock support, and compatible bridge configuration. It selects phylink, Sparx5 SERDES PHY, reset controller, VCAP, and FDMA. `SPARX5_DCB` defaults to enabled when its dependencies are satisfied. `LAN969X_SWITCH` depends on the base driver and adds page-pool support for the LAN969x FDMA path.

## Dependencies
- Kernel network switchdev, bridge, DCB, PTP, phylink, VCAP, FDMA, reset controller, and device-tree configuration.
- Architecture symbols `ARCH_SPARX5` and `ARCH_LAN969X`, with `COMPILE_TEST` for build coverage.
- `PAGE_POOL` for LAN969x receive buffer management.

## Integration Points
- The Makefile consumes these symbols to include base, DCB, debugfs, and LAN969x object files.
- Selected subsystems must provide the headers and symbols used by the Sparx5 source set.
- Distribution kernel configs use these symbols to decide whether the driver is built in, modular, or excluded.

## Risks
- `SPARX5_DCB` defaults to `y`, so enabling DCB in the kernel can silently add more driver code and runtime operations.
- `LAN969X_SWITCH` is a bool under the base object, not a separate module, so LAN969x support is compiled into `sparx5-switch.o` when selected.
- Missing selected subsystems or mismatched architecture constraints can hide build problems unless `COMPILE_TEST` coverage is used.

## Test/Build Signals
- Important builds include `SPARX5_SWITCH=m`, `SPARX5_DCB=y/n`, `LAN969X_SWITCH=y/n`, and `COMPILE_TEST=y`.
- Expected object inclusion is controlled by this file plus `sparx5/Makefile`.
- Configuration tests should confirm `PAGE_POOL`, `VCAP`, and `FDMA` are selected when LAN969x support is enabled.
