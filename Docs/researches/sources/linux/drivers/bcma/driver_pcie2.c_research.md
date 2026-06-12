# Research: sources/linux/drivers/bcma/driver_pcie2.c

## Purpose
This file handles initialization and limited runtime tuning for newer BCMA PCIe Gen2 cores. Its job is narrower than `driver_pci.c`: apply chip/revision-specific workarounds, program latency-tolerance reporting related registers, and set the host PCIe read-request size when the link comes up.

## Important APIs/Data Structures
- `bcma_core_pcie2_cfg_write(struct bcma_drv_pcie2 *pcie2, u32 addr, u32 val)`: indirect config-space write helper.
- `bcma_core_pcie2_war_delay_perst_enab()`: toggles a PERST/SPROM-load workaround in the clock-control register.
- `bcma_core_pcie2_hw_ltr_war()`: LTR workaround gated by core revision.
- `pciedev_reg_pm_clk_period()`: derives PM clock-period programming from PMU ALP clock.
- `void bcma_core_pcie2_init(struct bcma_drv_pcie2 *pcie2)`: main initialization entry.
- `void bcma_core_pcie2_up(struct bcma_drv_pcie2 *pcie2)`: runtime path that pushes `pcie_set_readrq()` to the host PCI device.
- State is centered on `struct bcma_drv_pcie2`, especially `core` and `reqsize`.

## Control Flow
- Initialization begins in `bcma_core_pcie2_init()`, which first checks an SPROM field and may write config address `0x4e0` for a specific link setting.
- It then derives `reqsize` from chip ID: BCM4360/BCM4352 use 1024-byte read requests, all other chips default to 128.
- The rest of the function is an ordered sequence of workarounds: PERST delay/SPROM-load handling for newer BCM4360 revisions, hardware LTR programming for revisions 2-13 except 10, a placeholder Gen2 clock-gating workaround, PM clock period registration, and two specific config writes labeled `180` and `182`.
- At runtime, `bcma_core_pcie2_up()` applies the chosen read-request size to the host `struct pci_dev`, logging an error if the PCI core rejects it.

## Dependencies
- BCMA register helpers/macros from `bcma_private.h`.
- `bcma_pmu_get_alp_clock()` via the bus chipcommon driver.
- Linux PCI `pcie_set_readrq()`.
- Chip and revision identifiers from BCMA core definitions.

## Integration Points
- `main.c` calls `bcma_core_pcie2_init()` when a `BCMA_CORE_PCIE2` core is discovered.
- `host_pci.c` uses `bcma_core_pcie2_up()` from `bcma_host_pci_up()` on PCI-hosted BCMA buses marked `host_is_pcie2`.
- PMU/ChipCommon state feeds the PM clock-period programming logic.

## Risks
- Several workarounds are magic-value writes with limited inline explanation and narrow revision guards.
- Some intended workarounds are still marked `TODO`/`#if 0`, so the implementation is knowingly incomplete compared with vendor logic.
- `bcma_core_pcie2_up()` assumes the bus has a valid `host_pci`; that is only true in PCI-hosted topologies.

## Test/Build Signals
- No module entry points; the file participates through BCMA core init.
- Runtime evidence is mostly indirect: Gen2 links train reliably, low-power/LTR behavior works on affected revisions, and `pcie_set_readrq()` succeeds with the chosen `reqsize`.
