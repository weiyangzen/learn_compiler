# Research: sources/linux/drivers/pci/controller/dwc/pcie-spacemit-k1.c

## Purpose
This file implements the SpacemiT K1 PCIe root-complex glue driver on top of the Synopsys DesignWare PCIe host framework. It supplies K1-specific PMU register programming, PHY/reset/clock sequencing, link-state detection, LTSSM control, MSI interrupt enabling, and root-port parsing.

## Important APIs and Data Structures
`struct k1_pcie` embeds `struct dw_pcie` and stores the K1 PHY, link-management MMIO base, PMU regmap, and PMU offset. The driver registers `k1_pcie_ops` for DesignWare link operations and `k1_pcie_host_ops` for host init/deinit. Key helpers include `k1_pcie_toggle_soft_reset()`, `k1_pcie_enable_resources()`, `k1_pcie_disable_aspm_l1()`, `k1_pcie_link_up()`, and `k1_pcie_parse_port()`.

## Control Flow
`k1_pcie_probe()` allocates state, looks up the `spacemit,apmu` syscon phandle with an offset, maps the `link` resource, fills the DesignWare root-port fields, holds the PHY in reset, enables the `vpcie3v3` regulator, parses the single child root port for its PHY, and calls `dw_pcie_host_init()`. Host init toggles soft reset, enables app clocks/resets, writes SpacemiT vendor/device IDs into DBI space, asserts PERST#, selects RC mode, initializes the PHY, deasserts PERST#, and disables ASPM L1. Link start releases the PHY reset, enables LTSSM, and enables MSI/top-level interrupts; link stop reverses that sequence.

## Dependencies
The file depends on DesignWare PCIe host APIs, PM runtime, syscon/regmap, reset and clock bulk APIs, a child-node PHY, regulator support, and K1-specific PMU/link register definitions. It uses PCIe timing constants such as `PCIE_T_PVPERL_MS` from shared PCIe code.

## Integration Points
It binds to `spacemit,k1-pcie` and expects device-tree resources named `link`, a `spacemit,apmu` phandle argument, a `vpcie3v3` supply, app clocks/resets consumed through `dw_pcie`, and one available child root-port node containing the PHY. DesignWare calls back into this file for host initialization, link start/stop, and link-up tests.

## Risks
The driver assumes only one root port and fails if no available child exists. The PMU writes are critical: incorrect offsets or missing regmap data can leave PERST#, RC mode, LTSSM, or PHY reset in the wrong state. The ASPM L1 disable is an explicit workaround for some NVMe errors and may reduce power savings. MSI interrupt enablement is direct MMIO without a local IRQ handler in this file, so correctness depends on DesignWare host MSI wiring.

## Test and Build Signals
Build coverage comes from compiling the platform driver with the DesignWare PCIe host framework. Runtime signals include successful probe, `dw_pcie_host_init()` success, link-up status requiring both `RDLH_LINK_UP` and `SMLH_LINK_UP`, and endpoint enumeration after PERST#/LTSSM sequencing. Useful failure signals are dev_err_probe messages for PMU, link mapping, supply, root-port parsing, and host initialization.
