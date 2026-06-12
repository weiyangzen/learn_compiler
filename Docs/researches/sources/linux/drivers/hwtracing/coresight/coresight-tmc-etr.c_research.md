# Research: sources/linux/drivers/hwtracing/coresight/coresight-tmc-etr.c

## Purpose
This file implements the CoreSight TMC-ETR sink backend. It allocates and programs trace capture buffers, supports sysfs and perf consumers, synchronizes captured trace data out of hardware, and provides panic-time crash trace preservation for reserved-memory ETR mode.

## Important APIs/Data Structures
Important structures include `struct etr_buf`, `struct etr_perf_buffer`, `struct etr_flat_buf`, `struct etr_sg_table`, and the generic `struct tmc_sg_table` page container exported through `tmc_alloc_sg_table()`, `tmc_free_sg_table()`, `tmc_sg_table_sync_table()`, `tmc_sg_table_sync_data_range()`, and `tmc_sg_table_get_data()`. Buffer behavior is abstracted through `struct etr_buf_operations`, with implementations for flat DMA buffers, TMC scatter-gather buffers, CATU-provided buffers, and reserved-memory buffers. Public CoreSight hooks are exposed through `tmc_etr_cs_ops`, `tmc_etr_get_buffer()`, `tmc_read_prepare_etr()`, `tmc_read_unprepare_etr()`, and `tmc_etr_get_sysfs_trace()`.

## Control Flow
Allocation starts in `tmc_alloc_etr_buf()`, which honors a user-preferred mode and then falls back across flat, TMC SG, CATU, and reserved modes based on IOMMU, hardware SG capability, CATU presence, requested size, and reserved memory availability. Hardware enablement goes through `tmc_etr_enable_hw()` and `__tmc_etr_enable_hw()`, which claim the device, program `RSZ`, circular mode, `AXICTL`, DBA, optional save/restore pointers, formatter control, trigger count, and capture enable. Disable paths flush and stop the TMC, synchronize sysfs data when needed, disable hardware, disclaim the device, and clear `drvdata->etr_buf`. Perf paths allocate per-event `etr_perf_buffer` wrappers; CPU-wide sessions share an `etr_buf` through an IDR keyed by owner PID, while per-thread sessions allocate independently. `tmc_update_etr_buffer()` stops the sink, syncs hardware pointers into an ETR buffer, copies data into the perf AUX ring, inserts barrier packets on overflow or truncation, and may re-enable the sink if the event remains active.

## Dependencies
The file depends on the CoreSight framework, TMC common helpers declared in `coresight-tmc.h`, ETM perf sink configuration, CATU integration, DMA mapping APIs, IOMMU detection, IDR/refcount synchronization, and low-level register access helpers. It assumes the common TMC probe layer has populated `struct tmc_drvdata` fields such as `base`, `csdev`, `size`, `max_burst_size`, `trigger_cntr`, capabilities, and optional reserved/crash metadata buffers.

## Integration Points
The main integration points are CoreSight sink operations for sysfs and perf, perf AUX buffer callbacks, exported SG table helpers used by CATU or other TMC code, CATU operation registration through `tmc_etr_set_catu_ops()`, sysfs buffer mode attributes in `coresight_etr_group`, and panic synchronization through `tmc_etr_sync_ops`. It also integrates with crashdata readers via reserved-memory metadata CRC generation and with the generic CoreSight path API through `tmc_etr_get_buffer()`.

## Risks
The highest-risk areas are buffer ownership and lifetime across sysfs/perf races, shared CPU-wide perf buffer IDR refcounting, DMA synchronization correctness, and hardware pointer translation for SG buffers. Error handling must avoid freeing buffers while readers are active and must avoid use-after-free when IDR contents do not match expected buffers. Reserved-memory mode can invalidate crash data when switching modes, and panic sync must preserve metadata ordering and CRC validity. Incorrect SG table population or sync range handling can corrupt captured trace or program invalid DMA addresses.

## Test/Build Signals
Build coverage requires CoreSight TMC ETR support and related kernel configs such as CATU or perf support where applicable. Useful runtime signals include successful sysfs enable/read/unprepare cycles, perf AUX trace capture in per-thread and CPU-wide modes, `buf_modes_available` and `buf_mode_preferred` sysfs behavior, absence of `TMC_STS_MEMERR` warnings, correct `PERF_AUX_FLAG_TRUNCATED` behavior under overflow, and successful panic metadata validation for reserved buffers.
