# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_fwif.h

## Purpose
Collects driver-side GuC firmware interface definitions used by multiple Xe GuC components: control register fields, ADS layouts, engine usage/activity records, page-fault descriptors, UM queue parameters, and reply formats.

## Important APIs/Data Structures
- `struct guc_klv_generic_dw_t`, `struct guc_update_exec_queue_policy_header`, and `struct guc_update_exec_queue_policy` model KLV policy update payloads.
- `GUC_CTL_*` macros define GuC load/control dword indexes and bitfields.
- `struct guc_policies`, `struct guc_gt_system_info`, and `struct guc_ads` describe ADS content passed to firmware.
- `struct guc_engine_usage*` and `struct guc_engine_activity*` define firmware-written stats records.
- `struct xe_guc_pagefault_desc`, `struct xe_guc_pagefault_reply`, and `struct xe_guc_acc_desc` define fault/access-counter wire formats.

## Control Flow
No executable flow is present. The file defines packed memory layouts and bitfield macros consumed by code that constructs GuC actions, maps shared buffers, parses G2H messages, and writes response descriptors.

## Dependencies
Includes Linux bit helpers, GuC capture/KLV/scheduler ABI headers, and Xe hardware-engine type definitions. It relies on `__packed` and bitfield masks to match firmware-visible binary layouts exactly.

## Integration Points
Used by ADS setup, GuC log/KLV helpers, engine activity, pagefault handling, scheduler policy updates, and UM queue initialization. It is a central ABI boundary between host driver and GuC firmware.

## Risks
Any layout drift, mask error, or missing reserved field can break firmware communication. Pagefault comments note that some encoded values currently match Xe pagefault enums by coincidence, which makes cross-layer enum changes risky.

## Test/Build Signals
Build validates symbol availability but not firmware compatibility. Stronger signals are successful GuC load, ADS handoff, pagefault handling, engine activity stats, and firmware ABI version compatibility tests.
