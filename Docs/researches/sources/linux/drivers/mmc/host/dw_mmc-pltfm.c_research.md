# Research: sources/linux/drivers/mmc/host/dw_mmc-pltfm.c

## Purpose

Provides generic platform-device glue for the Synopsys DesignWare MMC core and a small SoCFPGA-specific initialization callback. It allocates a DW MMC host from platform resources, maps registers, records the physical register base, and delegates full controller setup to `dw_mci_probe()`.

## Important APIs and Data Structures

- `dw_mci_pltfm_register()` is exported for generic and vendor platform drivers. It allocates a host, gets IRQ 0, maps MMIO resource 0, records `phy_regs`, stores driver data, and calls `dw_mci_probe()`.
- `dw_mci_pltfm_remove()` is exported and delegates to `dw_mci_remove()`.
- `dw_mci_socfpga_priv_init()` reads SD high-speed phase settings and programs an Altera sysmgr regmap.
- `socfpga_drv_data` installs the SoCFPGA init callback.
- `dw_mci_pltfm_match[]` binds generic `"snps,dw-mshc"`, `"altr,socfpga-dw-mshc"`, and `"img,pistachio-dw-mshc"`.

## Control Flow

Generic platform probe chooses driver data from the OF match when present and calls `dw_mci_pltfm_register()`. The common DW core later invokes the optional SoCFPGA init callback, which looks at `host->phase_map.phase[MMC_TIMING_SD_HS]`, resolves `"altr,sysmgr-syscon"`, converts phase degrees into 45-degree steps, and writes the timing value.

## Dependencies

The file depends on platform resources, OF matching, regmap/sysmgr helpers, MMC clock phase parsing done by the common DW core, and the shared DW MMC host APIs.

## Integration Points

Vendor platform drivers in this subset call `dw_mci_pltfm_register()` and use `dw_mci_pltfm_remove()` rather than duplicating allocation/resource handling. Generic compatible devices bind directly to this driver's own platform driver.

## Risks

The SoCFPGA callback treats missing sysmgr regmap as a warning and continues, so requested phase properties may not take effect. `dw_mci_pltfm_probe()` assumes the OF match lookup succeeds when `of_node` is present. `phy_regs` must be correct for external DMA address setup in the common core.

## Test and Build Signals

Build coverage includes generic platform DW MMC and SoCFPGA sysmgr/regmap support. Runtime signals include successful IRQ/resource mapping, common DW probe logs, and SoCFPGA warnings only when phase properties are present without a sysmgr phandle.
