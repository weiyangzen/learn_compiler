# Research: sources/linux/drivers/ufs/host/ufs-renesas.c

## Purpose
This file implements the Renesas R-Car UFS host variant driver. It performs one-time controller and PHY initialization sequences, applies firmware and NVMEM calibration data when available, and connects the Renesas platform device to the generic UFSHCD platform glue.

## Important APIs and Data Structures
`struct ufs_renesas_priv` stores optional firmware, calibration bytes, selected `pre_init` function, and an `initialized` guard. Variant callbacks are collected in `ufs_renesas_vops`: `ufs_renesas_init()`, `ufs_renesas_exit()`, `ufs_renesas_set_dma_mask()`, `ufs_renesas_setup_clocks()`, `ufs_renesas_hce_enable_notify()`, and `ufs_renesas_dbg_register_dump()`. Low-level helpers wrap indirect register and PHY writes, polling, reset-indirect updates, and compensation/slicer setup.

## Control Flow
Probe calls `ufshcd_pltfrm_init()` with Renesas vops. Variant init allocates private state, sets the `UFSHCD_QUIRK_HIBERN_FASTAUTO` quirk, and selects a pre-init sequence. If the SoC is ES1.0/ES1.1 or firmware/calibration acquisition fails, it falls back to the ES1.0 sequence. Otherwise it loads `r8a779f0_ufs.bin`, reads the `calibration` NVMEM cell, and uses the calibrated path. During HCE enable `PRE_CHANGE`, the selected pre-init sequence programs controller/PHY registers once and marks initialization complete.

## Dependencies
The file depends on UFSHCD platform glue, firmware loading, NVMEM, SoC revision matching, DMA mask APIs, runtime PM, iopoll helpers, and Renesas device tree matching for `renesas,r8a779f0-ufs`.

## Integration Points
It registers platform driver `ufshcd-renesas`, exposes firmware metadata through `MODULE_FIRMWARE`, delegates common resources to `ufshcd-pltfrm.c`, and uses UFSHCD vops for HCE sequencing, clock setup, DMA mask selection, exit cleanup, and debug dumps.

## Risks
The initialization sequences are long register scripts with tight delays and polling. A missed poll failure is logged but not returned from many helper paths, so hardware can continue in a partially configured state. Firmware or calibration absence silently chooses fallback init code, which may be correct only for older revisions. The driver forces a 32-bit DMA mask; platforms expecting wider DMA must align with that limitation.

## Test and Build Signals
Build requires firmware/NVMEM/runtime-PM/UFS platform support. Runtime signals include firmware request success or an intentional fallback log, valid calibration size when used, HCE enable completing once, link startup after pre-init, clean release of firmware on remove, and readable debug dumps around the Renesas register window.
