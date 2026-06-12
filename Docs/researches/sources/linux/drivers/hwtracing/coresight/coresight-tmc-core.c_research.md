# Research: sources/linux/drivers/hwtracing/coresight/coresight-tmc-core.c

## Purpose
Implements shared CoreSight Trace Memory Controller probing, common register operations, misc-device read interfaces, crash-data handling, runtime PM, and driver registration for ETB, ETF, and ETR configurations.

## Important APIs/data structures
Exports/common helpers include `tmc_wait_for_tmcready()`, `tmc_flush_and_stop()`, `tmc_enable_hw()`, `tmc_disable_hw()`, and `tmc_get_memwidth_mask()`. It configures `struct tmc_drvdata`, misc devices for trace reads and crash-data reads, sysfs attributes `trigger_cntr`, `buffer_size`, and `stop_on_flush`, and selects `tmc_etb_cs_ops`, `tmc_etf_cs_ops`, or `tmc_etr_cs_ops` based on hardware configuration.

## Control flow
Probe maps the programming resource, reads `CORESIGHT_DEVID`, derives config type and memory width, chooses buffer size, maps optional reserved crash regions, assigns CoreSight descriptor type/subtype/ops, parses platform data, registers the CoreSight device, and registers a misc character device. Opens call type-specific read-prepare functions, reads copy trace chunks to userspace, and release calls read-unprepare. Crash-data validation checks version, metadata validity, reserved buffer address, and CRCs before registering a crash misc device.

## Dependencies
Depends on TMC register definitions and ETR/ETF helpers from `coresight-tmc.h` and related implementation files, CoreSight platform data, AMBA/platform buses, DMA/IOMMU configuration for ETR, reserved memory, misc devices, runtime PM, and CoreSight claim/lock helpers.

## Integration points
This is the common probe and character-device layer used by ETB/ETF support in `coresight-tmc-etf.c` and ETR support in the companion ETR implementation. CoreSight path code calls the selected sink/link operations through the descriptor installed here.

## Risks
The `out:` path still checks crash-data validity even after some probe errors, so `drvdata` fields must be initialized enough for those helpers. ETR setup requires non-secure access and a valid DMA mask. Reserved-memory crash recovery relies on firmware-provided `tracedata` and `metadata` regions plus valid CRCs. `buffer_size` is mutable only for ETR and must be page-aligned.

## Test/build signals
Builds as the TMC CoreSight driver. Runtime signals include successful ETB/ETF/ETR probe, correct `/dev/<tmc>` misc node, readable trace data after sysfs runs, valid crash-data node when metadata checks pass, and working runtime suspend/resume clocks.
