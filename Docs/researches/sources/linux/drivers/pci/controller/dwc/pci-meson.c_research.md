# Research: sources/linux/drivers/pci/controller/dwc/pci-meson.c

## Purpose
This file implements the Amlogic Meson AXG/G12A DesignWare PCIe root-complex driver. It manages Meson-specific reset, clock, PHY, GPIO PERST#, configuration registers, link training start, link-up detection, and a config-space quirk for the root-port class code.

## Important APIs/Data Structures
`struct meson_pcie` embeds `struct dw_pcie` and stores Meson CFG register base, clock resources, reset controls, reset GPIO, and PHY. `struct meson_pcie_clk_res` groups port/general/pclk clocks. `struct meson_pcie_rc_reset` groups port and APB resets.

Important callbacks are `meson_pcie_host_ops` and `dw_pcie_ops`. The host init callback replaces root bridge ops with `meson_pci_ops`, while DWC ops provide `.link_up` and `.start_link`.

## Control Flow
`meson_pcie_probe()` allocates state, sets DWC ops, defaults to one lane, obtains PHY/reset GPIO/resets/memory, powers on the PHY, toggles resets, enables clocks, stores drvdata, and enters `dw_pcie_host_init()`.

`meson_pcie_start_link()` sets the Meson LTSSM enable bit and toggles the endpoint reset GPIO. `meson_pcie_link_up()` checks SMLH and RDLH link-up bits in `PCIE_CFG_STATUS12`. `meson_pcie_host_init()` installs custom root-bus config ops and programs max payload/read-request sizes to 256 bytes.

## Dependencies
The driver depends on Linux PHY, clock, reset, GPIO descriptor, platform resource, PCI, and DWC host APIs. Compatible strings are `"amlogic,axg-pcie"` and `"amlogic,g12a-pcie"`. It also supports old DTs that named the DBI resource `"elbi"` by assigning that mapping to both `elbi_base` and `dbi_base`.

## Integration Points
It uses generic DWC host initialization and root config mapping, but replaces root config reads with `meson_pcie_rd_own_conf()` so reads of `PCI_CLASS_REVISION` synthesize `PCI_CLASS_BRIDGE_PCI_NORMAL`. The generic DWC core still handles iATU, host enumeration, MSI, and debugfs.

## Risks
The class-code fabrication exists because software cannot program `PCI_CLASS_DEVICE` on Meson AXG; regressions here can make the root port enumerate with the wrong class. Probe error paths power off the PHY but rely on devm clock cleanup actions for clocks. Reset timing is hard-coded to 500 us. The source snapshot shows a duplicated `struct device *dev` declaration in `meson_size_to_payload()`, which is a build-risk signal.

## Test/Build Signals
Compile with Meson PCIe enabled and verify the duplicate declaration issue. Runtime signals include successful PHY power-on/reset, clock enablement at 100 MHz for the port clock, root-port class reads returning PCI bridge class, link-up messages from the generic DWC wait path, and stable enumeration behind the RC with 256-byte payload/read-request settings.
