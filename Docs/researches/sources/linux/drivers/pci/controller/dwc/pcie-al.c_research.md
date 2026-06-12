# Research: sources/linux/drivers/pci/controller/dwc/pcie-al.c

## Purpose
This file supports Amazon Annapurna Labs PCIe controllers in two forms: an ACPI ECAM quirk path for AMZN0001 root complexes and a Device Tree DesignWare host driver for Alpine v2/v3 controllers. The common theme is nonstandard root-bus filtering and target-bus programming for limited ECAM windows.

## Important APIs/Data Structures
The ACPI path uses `struct al_pcie_acpi` and exports `const struct pci_ecam_ops al_pcie_ops`. The DT path uses `struct al_pcie`, which stores the DWC pointer, controller register base, ECAM size, revision ID, register offsets, and target-bus state. `struct al_pcie_target_bus_cfg` tracks which bus bits are supplied by ECAM address bits and which must be programmed into the controller.

## Control Flow
For ACPI, `al_pcie_init()` allocates state, obtains DBI resources via `acpi_get_rc_resources()`, maps them, and stores the state in `cfg->priv`. `al_pcie_map_bus()` routes root-bus slot 0 accesses to DBI and filters other root-bus devices, while downstream buses use generic ECAM mapping.

For DT, `al_pcie_probe()` records the ECAM size from the `"config"` resource, marks `pp.native_ecam = true`, maps the `"controller"` resource, stores drvdata, and calls `dw_pcie_host_init()`. `al_pcie_host_init()` installs `al_child_pci_ops`, detects revision, selects register offsets, and calls `al_pcie_config_prepare()` to program target bus and secondary/subordinate bus fields.

## Dependencies
The file depends on PCI ECAM, ACPI PCI root helpers, optional `CONFIG_ACPI && CONFIG_PCI_QUIRKS`, optional `CONFIG_PCIE_AL`, Device Tree resources, and the DWC host core.

## Integration Points
The ACPI path integrates by exposing ECAM ops to the PCI core. The DT path integrates through `dw_pcie_host_init()` but sets `pp.native_ecam` and custom child config ops, so the generic DWC host does not create its own ECAM mapping. `al_child_pci_ops` dynamically reprograms controller target bus state before ECAM config access.

## Risks
The controller splits bus addressing between ECAM address bits and a controller register; wrong ECAM size or bus resource values can misroute config cycles. Revision detection maps device IDs to controller register offsets, so unsupported IDs fail probe. The source snapshot includes a duplicated `struct dw_pcie_rp *pp = bus->sysdata;` declaration in `al_pcie_conf_addr_map_bus()`, which is a build-risk signal.

## Test/Build Signals
Build both ACPI quirk and DT driver configurations. Runtime signals include successful DBI mapping for ACPI segment resources, root-bus filtering of nonzero slots, revision log output, valid `"config"` and `"controller"` DT resources, target-bus register updates as enumeration crosses ECAM mask boundaries, and correct child bus enumeration beyond the root port.
