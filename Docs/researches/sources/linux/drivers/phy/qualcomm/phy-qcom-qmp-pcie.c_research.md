# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcie.c

## Purpose

This file implements the Qualcomm QMP PCIe PHY platform driver. It provides the Linux PHY provider for many Qualcomm PCIe PHY compatibles, maps the SerDes/PCS/TX/RX register windows, applies SoC-specific register initialization tables, manages regulators, resets and clocks, and exposes fixed-rate pipe and optional PHY aux clock outputs to the device tree clock framework.

## Important APIs/Data Structures

- `enum qphy_reg_layout` names the small set of PCS control/status registers whose offsets vary by PHY generation: software reset, start control, PCS status, and power-down control.
- `pciephy_v*_regs_layout` arrays bind those logical register roles to generation-specific offsets from common QMP PCS headers.
- `struct qmp_pcie_offsets` describes sub-block placement inside one MMIO resource: `serdes`, `pcs`, `pcs_misc`, `pcs_lane1`, `tx`, `rx`, second-lane blocks, Z-lane blocks, and lane-shared blocks.
- `struct qmp_phy_cfg_tbls` groups init tables for SerDes, TX, RX, PCS, PCS_MISC, PCS_LANE1, lane-shared, and special TXZ/RXZ blocks.
- `struct qmp_phy_cfg` is the per-compatible contract: lane count, offsets, base and RC/EP override tables, reset and regulator names, register layout, power-down bits, status bit, and clock rates.
- `struct qmp_pcie` is runtime state: mapped IO bases, clock/reset/regulator handles, selected RC/EP mode, fixed-rate clock objects, optional no-CSR reset, and optional four-lane port-B mapping.
- PHY operations are exposed through `qmp_pcie_phy_ops` using `.power_on`, `.power_off`, and `.set_mode`.

## Control Flow

Probe allocates `struct qmp_pcie`, reads match data from `qmp_pcie_of_match_table`, initializes optional bulk clocks, resets, and regulators, then parses either the legacy child-node binding or the modern single-resource binding. Modern parsing maps a base resource and computes sub-block pointers from `struct qmp_pcie_offsets`; legacy parsing maps child resources by index and has special handling for SDM845 QHP and IPQ6018 PCS_MISC layout. Probe then registers the pipe and optional aux clock providers, creates the PHY, stores driver data, and registers the OF PHY provider.

Power-on is split across `qmp_pcie_init()` and `qmp_pcie_power_on()`. Init checks whether an optional `phy_nocsr` reset plus existing hardware bits allow skipping register programming, enables regulators, asserts/deasserts resets as needed, and enables the common clock set. Power-on asserts power-down control bits, selects RC or EP override tables according to `qmp->mode`, programs the init tables with `qmp_pcie_init_registers()`, enables pipe clocks, deasserts no-CSR reset, releases PCS reset, starts SerDes and PCS, and polls the PCS status register until the configured status bit clears.

Power-off disables pipe clocks and, unless no-CSR reset preservation is in use, reasserts PCS reset, stops SerDes/PCS, and clears power-down control. Disable then runs `qmp_pcie_exit()` to assert resets, disable common clocks, and disable regulators.

## Dependencies

The driver depends on kernel clock, reset, regulator, regmap/syscon, IO, polling, platform device, OF, and generic PHY APIs. It consumes `phy-qcom-qmp-common.h` helpers such as `qmp_configure()` and `qmp_configure_lane()`, common register bit definitions from `phy-qcom-qmp.h`, PCIe PCS offset headers listed near the top of the file, QHP/QSERDES generation headers, and PCIe PHY mode values from `<linux/phy/pcie.h>`.

## Integration Points

Device-tree compatibles in `qmp_pcie_of_match_table` select the right `struct qmp_phy_cfg`. The PHY core calls the exported operations when PCIe controllers request and power the PHY. Device-tree clock consumers can obtain the fixed pipe clock, and when `aux_clock_rate` is configured they can also request the PHY aux clock using QMP PCIe clock IDs. The optional `qcom,4ln-config-sel` syscon property controls whether four-lane designs initialize a second port resource.

## Risks

The largest risk is offset/table mismatch: every init table assumes the selected sub-block offsets and header constants match the underlying PHY generation. RC and EP mode overrides are optional and layered over base tables, so missing overrides can silently produce a PHY that probes but trains poorly. The skip-init path relies on bootloader-programmed state and exact register bits; stale or partially programmed hardware can bypass driver initialization. Four-lane port-B setup repeats lane programming against another resource, so incorrect `tcsr_4ln_config` or offsets can write the wrong window. Poll timeout only reports initialization failure after programming has already touched many registers.

## Test/Build Signals

Build coverage requires this file and all included QMP headers to compile as the `qcom-qmp-pcie-phy` platform driver module or built-in driver. Probe success should show valid resource, clock, reset, regulator, and PHY-provider registration paths. Runtime signals are successful `set_mode()` for RC or EP, clean regulator/reset/clock sequencing, pipe clock registration, and PCS status clearing before `PHY_INIT_COMPLETE_TIMEOUT`. Failures usually surface as `failed to get resets`, `Init sequence not available`, pipe clock errors, no-CSR reset errors, or `phy initialization timed-out`.
