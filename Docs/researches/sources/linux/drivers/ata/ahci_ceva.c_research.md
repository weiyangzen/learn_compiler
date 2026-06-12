# Research: sources/linux/drivers/ata/ahci_ceva.c

## Purpose
`ahci_ceva.c` is the CEVA/Xilinx AHCI platform glue driver. It programs CEVA vendor-specific host and PHY timing registers, forces controller resource sequencing through resets and PHY power-on, and masks unsupported DEVSLP advertising from IDENTIFY data.

## Important APIs/Data Structures
- `struct ceva_ahci_priv`: stores per-port timing words (`pp2c`..`pp5c`), AXI cache-control state, a CCI coherency flag, and feature flags such as `CEVA_FLAG_BROKEN_GEN2`.
- `ceva_ahci_read_id()`: clears the DEVSLP bit in IDENTIFY word 78 because the hardware does not support device sleep.
- `ahci_ceva_setup()`: central CEVA register programming routine for AXI width/IDs, cache control, OOB timing, retry timing, RX watermark, and forced speed selection.
- `ceva_ahci_platform_enable_resources()`: custom regulator/clock/reset/PHY sequencing.
- Device-tree timing properties: `ceva,p*-cominit-params`, `ceva,p*-comwake-params`, `ceva,p*-burst-params`, `ceva,p*-retry-params`, plus optional `ceva,broken-gen2`.

## Control Flow
Probe allocates `ceva_ahci_priv`, gets generic AHCI resources, acquires an optional exclusive reset control, and performs the custom resource-enable sequence. It then reads all mandatory timing arrays from DT into the per-port CEVA private structure, checks DMA coherency to decide whether AXI cache-control bits should be programmed, stores the private object in `hpriv->plat_data`, runs `ahci_ceva_setup()`, and activates the host with `ahci_platform_init_host()`.

The custom resource path is important: enable regulators, enable clocks, assert controller reset, initialize each PHY, deassert reset, and only then power the PHYs on. Resume repeats this same resource-enable path, reapplies all CEVA-specific register programming via `ahci_ceva_setup()`, and finishes with `ahci_platform_resume_host()`.

## Dependencies
- Generic AHCI platform helpers, but not the stock `ahci_platform_enable_resources()` sequencing.
- Linux reset-controller API, generic PHY API, and device-tree property parsing.
- libata IDENTIFY helpers through `ata_do_dev_read_id()`.

## Integration Points
- Uses the shared `struct ahci_host_priv` and `ahci_platform_ops`, with only `.read_id` overridden.
- The DT timing arrays are the core firmware interface; without them the driver intentionally fails probe.
- Coherency detection through `device_get_dma_attr()` influences whether AXI cache attributes are programmed.

## Risks
- Probe is hard-dependent on several DT timing properties; any board description drift causes immediate `-EINVAL`.
- The controller resource sequence is stricter than the generic platform path; reordering reset and PHY operations could leave the link unstable.
- For `ceva,broken-gen2`, the driver drops to Gen1 speed by programming `PORT_SCR_CTL`; that is safe but performance-limiting if the quirk is over-applied.
- The driver edits IDENTIFY data to hide DEVSLP support, so higher layers see a capability set different from raw device output.

## Test/Build Signals
- Build/registration signals are `module_platform_driver(ceva_ahci_driver)` and `ceva_ahci_of_match[]`.
- PM support is explicit through `SIMPLE_DEV_PM_OPS(ahci_ceva_pm_ops, ...)`.
- Runtime validation hinges on successful DT property parsing, PHY bring-up, and correct CEVA register programming before host activation.
