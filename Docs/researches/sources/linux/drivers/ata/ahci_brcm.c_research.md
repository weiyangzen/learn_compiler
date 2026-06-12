# Research: sources/linux/drivers/ata/ahci_brcm.c

## Purpose
`ahci_brcm.c` is the Broadcom SATA3 AHCI platform glue driver. It wraps the generic AHCI platform logic with Broadcom-specific top-control register programming, PHY power sequencing, endian configuration, ALPM tuning, reset-controller handling, and a custom read-ID recovery path.

## Important APIs/Data Structures
- `enum brcm_ahci_version`: selects per-SoC behavior for BCM7425, BCM7445, NSP, and BCM7216.
- `enum brcm_ahci_quirks`: currently used to skip PHY enable on select variants.
- `struct brcm_ahci_priv`: stores `top_ctrl`, detected `port_mask`, version, quirk bits, and reset controls.
- Register helpers `brcm_sata_readreg()` and `brcm_sata_writereg()` abstract MIPS big-endian MMIO behavior.
- PHY sequencing helpers: `brcm_sata_phy_enable()`, `brcm_sata_phy_disable()`, `brcm_sata_phys_enable()`, `brcm_sata_phys_disable()`.
- `brcm_sata_init()`: programs endianness in the top-level bus control block.
- `brcm_sata_alpm_init()`: enables ALPM support and stretches wake timing.
- `brcm_ahci_read_id()`: retries IDENTIFY after forcing a PHY/clock recovery sequence.

## Control Flow
`brcm_ahci_probe()` allocates `brcm_ahci_priv`, resolves the SoC version from `of_match`, maps the Broadcom top-control register block, acquires reset controls, and gets generic AHCI resources. It stamps `hpriv->flags` with `AHCI_HFLAG_WAKE_BEFORE_STOP` and `AHCI_HFLAG_NO_WRITE_TO_RO`, adds variant-specific flags like `AHCI_HFLAG_DELAY_ENGINE` or `AHCI_HFLAG_NO_NCQ`, resets the SoC blocks, enables clocks and regulators, programs endianness, detects the implemented port mask, powers up PHYs, tunes ALPM, enables generic PHYs, and finally calls `ahci_platform_init_host()`.

The custom `read_id` path first tries `ata_do_dev_read_id()`. On failure it disables host interrupts, power-cycles the Broadcom PHY and AHCI clocks, reinitializes generic PHYs with `phy_init()` and `phy_calibrate()`, reenables interrupts, and retries IDENTIFY. Suspend disables Broadcom PHYs, calls platform suspend, then asserts or rearms Broadcom resets. Resume reverses that sequence manually instead of calling `ahci_platform_resume()` directly because clocks and regulators are already partially enabled by the driver-specific path.

## Dependencies
- Generic AHCI platform framework: `ahci_platform_get_resources()`, `ahci_platform_enable_clks()`, `ahci_platform_enable_regulators()`, `ahci_platform_enable_phys()`, `ahci_platform_init_host()`, `ahci_platform_resume_host()`.
- Generic libata/AHCI operations through `ahci_ops`.
- Linux reset-controller API and generic PHY framework.
- Device-tree `of_match` data for SoC versioning.

## Integration Points
- Integrates with the shared `struct ahci_host_priv` via `hpriv->plat_data`, `hpriv->flags`, and the `ahci_brcm_platform_ops` override table.
- The driver-specific port ops override `.host_stop` and `.read_id` while inheriting the normal AHCI data path.
- Broadcom suspend/resume intentionally bypasses part of the generic platform resume helper to avoid double-counting resource enables.

## Risks
- The read-ID recovery path directly toggles clocks and PHY state after an IDENTIFY failure; sequencing errors here can create hard-to-debug link flaps.
- Endianness handling is architecture-sensitive and explicitly special-cased for big-endian MIPS.
- Port-mask detection assumes the implemented-port register reflects the Broadcom PHY topology; mismatch generates warnings and can leave ports inaccessible.
- Resume reconstructs generic resource state manually, so future changes in `ahci_platform_resume()` may not propagate automatically.

## Test/Build Signals
- Registration signals are `module_platform_driver(brcm_ahci_driver)` and the `ahci_of_match[]` device table.
- PM coverage is explicit through `SIMPLE_DEV_PM_OPS(ahci_brcm_pm_ops, ...)`.
- Runtime success signals are successful top-control endianness setup, port-mask detection, PHY bring-up, and recovery from failed IDENTIFY without permanently losing interrupts.
