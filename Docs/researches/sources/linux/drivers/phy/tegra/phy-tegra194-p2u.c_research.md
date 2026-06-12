# Research: sources/linux/drivers/phy/tegra/phy-tegra194-p2u.c

## Purpose
This file implements the NVIDIA Tegra194/Tegra234 PIPE2UPHY generic PHY driver. It programs P2U control registers for PCIe equalization, debounce timing, SKP size protection, L2 exit rate-change support, and Tegra234 direction-search behavior.

## Important APIs/Data Structures
`struct tegra_p2u_of_data` carries SoC behavior, currently `one_dir_search`. `struct tegra_p2u` stores MMIO base, optional `skip_sz_protection_en`, and matched SoC data. `ops` exposes `.power_on` and `.calibrate`.

## Control Flow
Probe matches SoC data, maps the named `ctl` resource, reads optional `nvidia,skip-sz-protect-en`, creates the PHY, and registers a simple provider. Power-on optionally enables SKP size protection, disables Gen3 periodic EQ while enabling initial preset training, enables Gen4 initial preset training, programs RX debounce, and for Tegra234 clears fine-grain direction search twice. Calibrate enables L2 exit rate-change support.

## Dependencies
The driver depends on platform MMIO, OF match data, generic PHY, and relaxed read/write helpers. It has no explicit clocks or resets in this file.

## Integration Points
OF compatibles are `nvidia,tegra194-p2u` and `nvidia,tegra234-p2u`. Tegra PCIe controller drivers consume the PHY through `of_phy_simple_xlate` and call power/calibrate hooks as part of link setup.

## Risks
The driver assumes the `ctl` resource is present and that external controller logic manages any clocks/resets. Optional SKP size protection is board-property controlled, so retimer support depends on correct DT. The SoC data pointer is cast away from const in probe.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_TEGRA194_P2U`. Runtime signals include successful mapping of `ctl`, provider registration, and PCIe link stability with expected Gen3/Gen4 equalization and debounce settings.
