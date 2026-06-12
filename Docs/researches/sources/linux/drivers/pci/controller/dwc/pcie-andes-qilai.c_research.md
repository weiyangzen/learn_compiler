# Research: sources/linux/drivers/pci/controller/dwc/pcie-andes-qilai.c

## Purpose
This file implements the Andes QiLai DesignWare PCIe root-complex driver. It supplies QiLai-specific APB register handling for LTSSM start, link-up detection, MSI interrupt enablement, and IO Coherence Port cache behavior while relying on the generic DWC host core for host bridge setup.

## Important APIs/Data Structures
`struct qilai_pcie` embeds `struct dw_pcie` and stores the APB register base. `qilai_pcie_ops` provides `.link_up` and `.start_link`. `qilai_pcie_host_ops` provides `.init` for MSI enable and `.post_init` for IOCP cache setup.

Important registers include `PCIE_INTR_CONTROL1`, `PCIE_LOGIC_COHERENCY_CONTROL3`, `PCIE_GEN_CONTROL2`, and `PCIE_REGS_PCIE_SII_PM_STATE`. The IOCP setup writes ARCACHE/AWCACHE mode and value fields to write-back read/write-allocate.

## Control Flow
`qilai_pcie_probe()` allocates the embedded DWC state, stores platform drvdata, assigns DWC and host ops, enables parent DT range handling, sets the `REQ_RES` capability so the generic core requests clocks/resets, maps the `"apb"` resource, enables runtime PM without callbacks, and calls `dw_pcie_host_init()`.

During host init, `qilai_pcie_host_init()` enables MSI signaling in APB control. Generic DWC host initialization proceeds through resources, MSI/iATU, RC setup, and link start. `qilai_pcie_start_link()` sets the LTSSM enable bit in APB. After host probe, `qilai_pcie_host_post_init()` programs IOCP coherency fields.

## Dependencies
The driver depends on bitfield helpers, platform MMIO mapping, runtime PM, Device Tree compatible matching, DWC host APIs, and generic clock/reset resource support through `REQ_RES`. The compatible string is `"andestech,qilai-pcie"`.

## Integration Points
QiLai integrates through `dw_pcie_host_init()`, generic DWC resource acquisition, DWC DBI helpers, and the generic DWC link-wait path. `pci->use_parent_dt_ranges = true` affects parent bus offset handling in `dw_pcie_parent_bus_offset()`.

## Risks
Coherency configuration happens in `.post_init`, after host enumeration, so any early DMA behavior must not depend on IOCP settings before that point. Link-up requires both SMLH and RDLH bits. MSI requires an APB enable separate from generic DWC MSI setup. Parent DT ranges must correctly describe address translation because this driver intentionally uses them.

## Test/Build Signals
Build with the QiLai compatible and DWC host support. Runtime signals include successful `"apb"` mapping, generic resource acquisition due to `REQ_RES`, MSI control bit set, link-up based on APB PM-state bits, IOCP cache fields updated after host probe, and absence of DWC parent-bus-offset warnings for the platform DT.
