# Research: sources/linux/drivers/pci/controller/pcie-mediatek.c

## Purpose
This file implements the earlier MediaTek PCIe host controller driver for MT2701/MT7623 v1 style controllers and MT2712/MT7622/MT7629/AN7583 v2 style controllers. It manages per-port clocks, resets, PHYs, link startup, config-space access, INTx/MSI domains for v2, runtime/system PM, and PCI host bridge registration.

## Important APIs/Data Structures
`struct mtk_pcie` holds shared host state: device, optional subsystem MMIO base, optional syscon config regmap, free clock, list of ports, and SoC descriptor. `struct mtk_pcie_port` records per-port MMIO base, reset, clocks, PHY, slot, IRQ, INTx domain, MSI inner domain, MSI allocation lock, and MSI bitmap. `struct mtk_pcie_soc` supplies per-generation PCI ops, startup callback, IRQ setup callback, device ID fixup, and quirks.

There are two config paths: `mtk_pcie_ops` maps shared config registers for v1, while `mtk_pcie_ops_v2` emits config TLP headers through per-port registers. MSI support uses `mtk_msi_parent_ops`, `mtk_msi_bottom_irq_chip`, and a 32-entry bitmap per port.

## Control Flow
Probe allocates a host bridge, initializes `struct mtk_pcie`, calls `mtk_pcie_setup()`, assigns host bridge ops/sysdata/MSI-domain policy, and runs `pci_host_probe()`. Setup parses either child port nodes or a single domain-number based port, powers up the PCIe subsystem and free clock, then enables each parsed port. Port parsing maps `portN`, gets required and optional clocks, reset, optional PHY, and IRQ domains if the SoC uses them.

Port enable prepares clocks in dependency order, toggles reset, initializes/powers PHY, then invokes the SoC startup callback. v1 startup toggles PERST in shared registers, waits for link, enables port interrupt, maps DDR through BAR0, fixes class/revision, configures flow-control credit and FTS. v2 startup enables LTSSM/ASPM, handles reset bits unless skipped, fixes vendor/class/device IDs as needed, polls link, unmasks INTx/MSI, and configures AHB/AXI translation windows. AN7583 additionally programs a PBus syscon aperture before v2 startup.

## Dependencies
The driver depends on OF PCI parsing, platform resources named per port, clocks, resets, PHY, runtime PM, syscon/regmap, irqdomain/MSI library, chained IRQs, PCI host bridge APIs, and shared PCI timing constants from `../pci.h`.

## Integration Points
The OF match table selects SoC data for `airoha,an7583-pcie`, `mediatek,mt2701-pcie`, `mediatek,mt7623-pcie`, `mediatek,mt2712-pcie`, `mediatek,mt7622-pcie`, and `mediatek,mt7629-pcie`. Child nodes provide devfn/slot identity. Optional shared resources include `subsys`, global `mediatek,generic-pciecfg`, `free_ck`, `pcie-rstN`, `pcie-phyN`, and AN7583 `mediatek,pbus-csr`. The interrupt handler dispatches INTx and MSI from per-port status registers into domains consumed by PCI endpoints.

## Risks
Port state is removed from the list when link startup fails, so later PM paths only operate on remaining ports; this is intentional but changes resource lifetime. v2 config access depends on walking bus hierarchy to identify the root port slot, so malformed bus topology assumptions can make config cycles hit the wrong port. `host->msi_domain` is assigned a boolean expression for `MTK_PCIE_NO_MSI`, which is unusual and relies on the surrounding PCI core expectations in this tree. Clock/PHY unwind paths must stay in the same order as enable paths. MSI is per-port and limited to 32 vectors.

## Test/Build Signals
Build requires PCI, OF, clocks, reset, PHY, runtime PM, irqdomain/MSI, and regmap/syscon. Runtime signals include `Port%d link down`, failed clock/PHY/reset messages, missing INTx controller nodes, failed MSI domain creation, and no-port powerdown behavior. Validation should cover both v1 and v2 config access, INTx/MSI delivery on v2 SoCs, AN7583 PBus setup, suspend/resume with endpoint removal, and multiple child port nodes.
