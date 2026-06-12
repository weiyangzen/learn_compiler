# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_ads_types.h

## Purpose

This header defines the compact driver-side state object for GuC ADS management. It records the BO that backs the firmware-visible ADS blob and the dynamic section sizes needed to compute layout offsets.

## Important APIs/Data Structures

- `struct xe_guc_ads` contains:
- `bo`, the GGTT-pinned Xe BO holding the ADS blob.
- `golden_lrc_size`, the total page-aligned space reserved for golden LRC images.
- `regset_size`, the size of GuC MMIO register save/restore lists.
- `ads_waklv_size`, the size reserved for ADS workaround KLV data.
- `capture_size`, the size reserved for GuC capture input lists.

## Control Flow

This file has no executable logic. `xe_guc_ads.c` fills the fields during `xe_guc_ads_init()` and recalculates several of them during `xe_guc_ads_init_post_hwconfig()`. Offset helpers then read these sizes to lay out dynamic regions of the ADS BO.

## Dependencies

It includes Linux types and forward-declares `struct xe_bo`. It intentionally does not expose firmware ABI layout details; those remain private to the implementation.

## Integration Points

The struct is embedded in `struct xe_guc` and is used by GuC initialization, ADS population, CT scheduler policy updates, capture-list registration, and post-load golden LRC population. The BO pointer is also used by GuC parameter construction to pass the ADS GGTT address to firmware.

## Risks

The fields are simple sizes, but they define firmware-visible memory layout. Incorrect initialization, stale post-hwconfig values, or mismatch between size calculation and offset calculation can corrupt adjacent ADS sections. `bo` must remain valid and mapped for all ADS population and firmware use.

## Test/Build Signals

Build coverage is provided by ADS and GuC compilation. Runtime signals include successful ADS BO allocation, valid GuC params pointing at `ads->bo`, and absence of GuC load errors caused by invalid ADS or register save/restore metadata.
