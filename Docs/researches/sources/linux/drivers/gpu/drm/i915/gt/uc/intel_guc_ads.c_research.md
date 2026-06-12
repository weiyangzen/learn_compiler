# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.c

## Purpose
This file builds, initializes, resets, and destroys the GuC Additional Data Struct (ADS), the GuC-visible memory blob that contains scheduling policies, system info, engine usage records, MMIO save/restore lists, golden contexts, workaround KLVs, capture lists, and firmware private data.

## Important APIs/Data Structures
`struct __guc_ads_blob` lays out the static ADS prefix. Public functions include `intel_guc_ads_create()`, `intel_guc_ads_destroy()`, `intel_guc_ads_init_late()`, `intel_guc_ads_reset()`, `intel_guc_ads_print_policy_info()`, `intel_guc_global_policies_update()`, `intel_guc_engine_usage_offset()`, and `intel_guc_engine_usage_record_map()`. Internal helpers compute section sizes/offsets and build `temp_regset` MMIO lists.

## Control Flow
Creation precomputes dynamic sizes for MMIO regsets, golden contexts, capture lists, and workaround KLVs, allocates a GuC-mapped VMA, maps it through `iosys_map`, and calls `__guc_ads_init()`. Initialization fills policies, engine masks, GT system info, mapping tables, capture lists, ADS pointers, MMIO reg-state lists, KLVs, and private-data address, then flushes the map. Late init fills golden context contents once engine default state exists.

## Dependencies
It depends on GuC firmware interface structures, capture helpers, GT engine masks, workaround lists, MCR steering, LRC context sizes, shmem utilities, GEM VMA allocation through `intel_guc_allocate_and_map_vma()`, and `iosys_map`.

## Integration Points
`intel_guc.c` creates/destroys ADS as part of GuC initialization. GuC firmware reads the ADS on startup/reset. Engine usage accounting, global policy updates, state capture, and reset recovery use ADS offsets and maps.

## Risks
ADS layout is firmware-facing and offset-sensitive. Dynamic size precomputation must match later population. Register save/restore lists must be sorted and deduplicated. Golden context data is initially reserved and filled later, so reset behavior depends on `intel_guc_ads_init_late()`.

## Test/Build Signals
Build signal is successful use of GuC ADS/FWIF definitions. Runtime signals include successful GuC firmware load, valid policy/status dumps, no capture allocation warnings, and reset reuse through `intel_guc_ads_reset()`.
