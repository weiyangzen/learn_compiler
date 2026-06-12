# Research: sources/linux/drivers/scsi/pm8001/pm8001_defs.h

## Purpose

`pm8001_defs.h` defines shared pm8001 driver constants and small enums for chip flavors, link speeds, data direction, port types, hardware limits, memory-region indexes, MPI status values, PHY controls, HBA flags, and PHY link state. It is a compact cross-file contract used by the core driver, chip implementations, and control paths.

## Important APIs and Data Structures

- `enum chip_flavors` lists supported controller IDs such as `chip_8001`, `chip_8008`, `chip_8009`, `chip_8018`, `chip_8074`, and related variants.
- `enum phy_speed` maps hardware link-rate nibbles to 1.5, 3, 6, and 12 Gbps capability bits.
- `enum data_direction` defines firmware-facing transfer direction flags: none, inbound, outbound, and by-recipient.
- `enum port_type` marks SAS and SATA port attachment.
- Capacity macros include `PM8001_MAX_CCB`, `PM8001_MPI_QUEUE`, `PM8001_MAX_INB_NUM`, `PM8001_MAX_OUTB_NUM`, `PM8001_CAN_QUEUE`, `PM8001_MAX_PHYS`, `PM8001_MAX_PORTS`, `PM8001_MAX_DEVICES`, and `PM8001_MAX_MSIX_VEC`.
- IOMB sizing macros distinguish SPC (`IOMB_SIZE_SPC`, 64 bytes) from newer SPCV-style controllers (`IOMB_SIZE_SPCV`, 128 bytes).
- I/O sizing macros derive `PM8001_MAX_DMA_SG` and `PM8001_MAX_SECTORS` from the 4 MiB maximum I/O size.
- `enum memory_region_num` indexes DMA regions for AAP1 event logs, IOP logs, NVMD buffers, firmware flash buffers, forensic memory, and the base count used to compute `USI_MAX_MEMCNT`.
- `enum mpi_err` gives simple MPI queue operation statuses.
- `enum phy_control_type` defines local PHY operations used by dispatch methods.
- `enum pm8001_hba_info_flags` differentiates initialization-time and runtime state.

## Control Flow

This header has no runtime code. Its values influence control flow throughout the driver: queue allocation limits, ring wrap-around, SG-list sizing, chip-family branching, link-rate decoding, PHY control request construction, and memory-map indexing.

## Dependencies

- It has no includes of its own and is designed to be included after basic kernel integer types are available through surrounding headers.
- `pm8001_hwi.c` uses `PM8001_MPI_QUEUE`, memory-region indexes, direction enums, PHY speeds, port types, HBA flags, and PHY state macros.
- `pm8001_ctl.c` uses chip flavor values, memory-region indexes, and queue constants indirectly through `pm8001_hba_info`.

## Integration Points

- The memory-region indexes must match allocation and initialization code in the broader pm8001 driver; `pm8001_ctl.c` and `pm8001_hwi.c` directly index `pm8001_ha->memoryMap.region[...]` with these enum values.
- `PM8001_MAX_CCB` bounds tag/CCB scans and the firmware tag space used by completion handlers.
- `PM8001_MAX_DEVICES` bounds fatal-error cleanup when deregistering all known devices.
- `PHY_SPEED_*` values are decoded by `pm8001_get_lrate_mode()` and must match firmware event encoding.
- `DATA_DIR_*` values are emitted into SSP/SATA request payloads through `data_dir_flags[]`.

## Risks

- Changing hardware limits affects memory allocation, queue arithmetic, and firmware ABI expectations; increases can expose memory or tag-array assumptions elsewhere.
- `USI_MAX_MEMCNT` is derived from maximum inbound and outbound queue counts, so any queue-count change changes memory-map sizing expectations.
- `PM8001_CAN_QUEUE` and `PM8001_MAX_CCB` must remain coherent with SCSI mid-layer queue depth and tag allocation behavior.
- Link-rate and PHY-state macros are small encoded values; mismatches with firmware event payloads would silently produce wrong link reporting.

## Test and Build Signals

- Compile coverage catches macro/enum references across the pm8001 driver.
- Runtime signals include successful HBA initialization, correct max queue/device/SG values in sysfs, correct SAS/SATA link-rate reporting, and stable command submission under queue pressure.
- Stress tests should focus on queue wrap-around, high CCB usage, large SG lists up to `PM8001_MAX_DMA_SG`, and device counts near supported limits.
