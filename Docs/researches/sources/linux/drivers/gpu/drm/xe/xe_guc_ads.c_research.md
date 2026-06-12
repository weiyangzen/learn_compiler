# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_ads.c

## Purpose

This file builds and populates the GuC Additional Data Structures blob. The ADS object is a single GGTT-pinned BO containing the GuC ADS header plus policies, GT system information, engine usage, UM queue parameters, register save/restore lists, golden LRC storage, workaround KLVs, capture lists, UM queues, and private firmware data.

## Important APIs/Data Structures

- `struct __guc_ads_blob` describes the fixed header portion and the start of dynamic register-set data.
- `xe_guc_ads_init()` computes initial sizes and allocates the ADS BO with slack for post-hwconfig golden LRC growth.
- `xe_guc_ads_init_post_hwconfig()` recalculates sizes after hwconfig-engine discovery and verifies the original allocation can hold changes.
- `xe_guc_ads_populate_minimal()` prepares enough ADS data for a minimal GuC load and hwconfig fetch.
- `xe_guc_ads_populate()` prepares the full submission-capable ADS.
- `xe_guc_ads_populate_post_load()` copies final golden LRC images after they are recorded.
- `xe_guc_ads_scheduler_policy_toggle_reset()` sends a policy update through CT using a transient GuC buffer.

## Control Flow

Size helpers compute offsets by laying out dynamic ADS sections in order and page-aligning each major region. Initialization calculates register-set size from each hardware engine's save/restore xarray plus extra registers and workarounds, calculates golden LRC size from enabled engine classes, gets worst-case capture input size from GuC capture, and reserves one page for workaround KLVs.

Minimal population zeroes the BO, initializes scheduling policies, writes golden LRC addresses, invalidates the mapping table, initializes doorbell info, and writes ADS pointers for policies, GT system info, and private data.

Full population zeroes the BO, fills engine enable masks, writes GuC MMIO save/restore register lists, initializes golden LRC addresses, maps GuC logical instances to physical engine instances, prepares capture lists, writes doorbell and workaround KLV data, and initializes UM queues when USM is supported. Post-load population copies `gt->default_lrc[class]` images into the ADS golden LRC region.

## Dependencies

The file depends on GuC ABI ADS structures and actions, GT registers, engine register definitions, BO/GGTT mapping, hardware engine iteration, LRC helpers, CCS mode, capture list APIs, CT send APIs, workaround state, MCR steering, and Xe map/MMIO helpers.

## Integration Points

`xe_guc.c` calls ADS init/populate during GuC load phases. `xe_guc_capture.c` supplies capture list sizes and list payloads. `xe_guc_ct.c` sends scheduler policy updates. Engine setup provides `hwe->reg_sr`, engine masks, mapping data, and default LRCs.

## Risks

ADS layout is consumed by firmware, so offset, alignment, and address mistakes can prevent GuC load or corrupt runtime behavior. Pre-hwconfig size estimates must be conservative enough for post-hwconfig recalculation. Capture list overflow is logged but must be avoided by sizing. MCR-steered register entries require correct group/instance encoding. Golden LRC initialization is split between address publication and later data copy, so ordering with first submission matters.

## Test/Build Signals

`xe_guc_ads_init()` allows error injection. Build signals include ABI struct availability and offset calculations compiling. Runtime signals include successful GuC load, absence of `INIT_DATA_INVALID` or `INIT_MMIO_SAVE_RESTORE_INVALID` load statuses, capture-size debug messages, and successful scheduler policy CT updates.
