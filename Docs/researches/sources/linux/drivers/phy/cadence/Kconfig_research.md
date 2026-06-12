# Research: sources/linux/drivers/phy/cadence/Kconfig

## Purpose
This Kconfig file declares the selectable Cadence PHY drivers available under `drivers/phy/cadence`. It controls whether Torrent, D-PHY TX, D-PHY RX, Sierra, and Salvo PHY driver objects can be built into the kernel or as modules.

## Important APIs/data structures
The file defines `CONFIG_PHY_CADENCE_TORRENT`, `CONFIG_PHY_CADENCE_DPHY`, `CONFIG_PHY_CADENCE_DPHY_RX`, `CONFIG_PHY_CADENCE_SIERRA`, and `CONFIG_PHY_CADENCE_SALVO`. Each symbol is `tristate`, selects `GENERIC_PHY`, and the D-PHY symbols additionally select `GENERIC_PHY_MIPI_DPHY`.

## Control flow
There is no runtime control flow. Kconfig dependency resolution determines which symbols can be selected. `PHY_CADENCE_TORRENT` requires `OF`, `HAS_IOMEM`, and `COMMON_CLK`; `PHY_CADENCE_DPHY` and `PHY_CADENCE_DPHY_RX` require `HAS_IOMEM && OF`; `PHY_CADENCE_SIERRA` requires `OF && HAS_IOMEM && RESET_CONTROLLER` plus `COMMON_CLK`; `PHY_CADENCE_SALVO` requires `OF && HAS_IOMEM`.

## Dependencies
All drivers depend on devicetree and memory-mapped I/O support. Torrent and Sierra also require common clock support, while Sierra requires reset controller support. D-PHY support depends on the generic MIPI D-PHY PHY option being selected by these symbols.

## Integration points
These symbols feed `drivers/phy/cadence/Makefile`, where each enabled symbol adds the corresponding object file. They also expose user-visible menu entries and help text for configuring Cadence PHY support in kernel builds.

## Risks
If a driver's C file grows a new subsystem dependency but this Kconfig is not updated, invalid configurations can compile-fail. Conversely, overbroad dependencies can hide a driver from valid platforms. The help text is brief, so it does not document compatible strings or platform-specific clock/reset requirements.

## Test/build signals
Useful signals are configuration matrix builds: enabling each symbol as `y` and `m`, verifying the matching object is compiled, and checking that dependencies prevent selection when `OF`, `HAS_IOMEM`, `COMMON_CLK`, `RESET_CONTROLLER`, or generic MIPI D-PHY prerequisites are unavailable.
