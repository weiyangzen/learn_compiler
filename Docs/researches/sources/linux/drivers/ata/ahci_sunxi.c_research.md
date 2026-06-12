# Research: sources/linux/drivers/ata/ahci_sunxi.c

## Purpose
`ahci_sunxi.c` is the Allwinner sunxi AHCI platform driver. It contains a fully custom PHY initialization sequence, a custom engine-start routine that programs the vendor DMA control register before starting the engine, and a module-parameter gate for PMP support because direct-attached devices break under the default PMP probing path.

## Important APIs/Data Structures
- Module parameter `enable_pmp`: opt-in PMP support because default hardware behavior is unsafe for direct-attached disks.
- Bit-manipulation helpers `sunxi_clrbits()`, `sunxi_setbits()`, `sunxi_clrsetbits()`, `sunxi_getbits()`.
- `ahci_sunxi_phy_init()`: long vendor-specific sequence that powers and calibrates the PHY with polling and timeout checks.
- `ahci_sunxi_start_engine()`: programs `AHCI_P0DMACR` transaction/burst sizes and then sets `PORT_CMD_START`.
- Driver flags: sets `AHCI_HFLAG_32BIT_ONLY`, `AHCI_HFLAG_NO_MSI`, `AHCI_HFLAG_YES_NCQ`, and optionally `AHCI_HFLAG_NO_PMP`.

## Control Flow
Probe gets generic resources with reset support, overrides `hpriv->start_engine` before the generic setup path runs, enables resources, performs PHY initialization, stamps host flags, optionally disables PMP unless `enable_pmp=1`, and activates the host through `ahci_platform_init_host()`. Resume reenables resources, reruns the PHY initialization sequence, and then resumes the host.

The PHY sequence itself is a tight MMIO script: clear/write vendor registers, wait for power-up completion, trigger calibration, poll for calibration completion, then enable runtime writes. Failure in either poll loop aborts with `-EIO`.

## Dependencies
- Generic AHCI platform framework.
- Common AHCI register definitions from `ahci.h`.
- Linux module parameter support.

## Integration Points
- Uses `hpriv->start_engine` override rather than a custom port-ops method, so the generic AHCI path still owns most engine behavior.
- The PMP module parameter alters generic AHCI capability advertisement by setting `AHCI_HFLAG_NO_PMP`.
- The file’s DMA-control comments explicitly align the vendor register layout with a TI-documented AHCI DMA control format, giving a clue for cross-vendor reasoning.

## Risks
- The PHY init sequence is mostly opaque “magic” values inherited from vendor code; edits are high-risk without hardware validation.
- Disabling PMP by default is a functional policy choice: enabling it for unsupported use cases breaks direct-attached disks.
- The custom start-engine path assumes a one-port controller and hardcodes `AHCI_P0DMACR`.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_sunxi_driver)` and the sun4i/sun8i OF table.
- PM is explicit through `SIMPLE_DEV_PM_OPS(ahci_sunxi_pm_ops, ...)`.
- Runtime signals include PHY power-up/calibration success, correct `start_engine` DMA setup, and stable direct-attached disk detection with PMP disabled by default.
