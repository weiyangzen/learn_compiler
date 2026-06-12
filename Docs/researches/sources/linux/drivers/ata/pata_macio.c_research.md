# Research: sources/linux/drivers/ata/pata_macio.c

## Purpose
- Implements a libata driver for Apple MacIO-family PATA controllers across multiple generations, from OHare/Heathrow through KeyLargo, UniNorth/K2, and Shasta.
- Consolidates wide hardware variation behind one driver by using controller-family timing tables, Apple platform feature calls, DBDMA, media-bay awareness, and both MacIO-bus and PCI attachment paths.

## Important APIs and Data Structures
- `struct pata_macio_priv` is the central runtime object, carrying controller kind, OF node, MacIO or PCI backing device, timing register cache, DMA table, MMIO bases, IRQ, and libata host pointer.
- `struct pata_macio_timing` plus the per-family timing arrays (`pata_macio_ohare_timings`, `..._kauai_timings`, `..._shasta_timings`) encode known-good PIO/MWDMA/UDMA register values.
- Core hooks include `pata_macio_set_timings()`, `pata_macio_dev_select()`, `pata_macio_qc_prep()`, `pata_macio_bmdma_setup/start/stop/status()`, `pata_macio_reset_hw()`, `pata_macio_sdev_configure()`, and the suspend/resume helpers.
- `pata_macio_invariants()` classifies the hardware variant from device-tree compatibility strings and selects the correct timing table and bus ID.

## Control Flow
- Module init registers both a PCI driver and a MacIO driver, but only on PowerMac systems.
- MacIO probe (`pata_macio_attach()`) and PCI probe (`pata_macio_pci_attach()`) both gather hardware resources and then converge on `pata_macio_common_init()`.
- `pata_macio_common_init()` computes supported masks from the selected timing table, allocates the host, maps taskfile/DMA/FCR registers, initializes cached timings, hard-resets/enables the hardware, and activates the libata host.
- During normal operation, device selection applies cached timing registers per target drive; DMA requests are converted into DBDMA command lists by `pata_macio_qc_prep()` and then driven through the Apple DBDMA engine.
- PM flows call `pata_macio_do_suspend()` and `pata_macio_do_resume()`, which coordinate libata state, Apple feature-control toggles, optional PCI state save/restore, and timing reapplication. Media-bay events can also freeze or abort the port asynchronously.

## Dependencies
- Depends on PowerMac-specific subsystems: OF/device-tree data, MacIO bus APIs, Apple feature calls, mediabay support, DBDMA register definitions, and optional PCI integration for later ASICs.
- Depends heavily on libata BMDMA and SCSI integration, including custom `sdev_configure` logic for alignment quirks.

## Integration Points
- Integrates with libata through custom `ata_port_operations`, `__ATA_BASE_SHT(DRV_NAME)`, `ata_host_activate()`, and libata suspend/resume/error-handling flows.
- Integrates with Apple platform firmware through `ppc_md.feature_call()` for reset/enable sequencing and OF properties such as `"cable-type"` and `"AAPL,bus-id"`.
- Integrates with storage stack policy via `pata_macio_sdev_configure()`, which constrains DMA alignment for OHare and K2/Shasta ATAPI devices.

## Risks
- This is one of the most hardware-specific drivers in the set: timing, reset, DMA, suspend, and cable-detect behavior all vary by controller family.
- DBDMA list construction must split around hardware segment-size limits; mistakes there would corrupt transfers or overrun the controller’s command table.
- Media-bay hotplug and mixed MacIO/PCI support make lifetime management subtle, especially around suspend/resume and detach ordering.

## Test/Build Signals
- Build coverage should include both MacIO and PCI attach paths, optional mediabay support, and PM code under `CONFIG_PM_SLEEP`.
- Runtime signals include the chipset-family activation log, drive-specific timing application, and alignment warnings/info for affected hardware.
- No dedicated tests exist; meaningful validation requires multiple PowerMac generations because timing tables, DMA behavior, and cable-detect logic differ by platform.
