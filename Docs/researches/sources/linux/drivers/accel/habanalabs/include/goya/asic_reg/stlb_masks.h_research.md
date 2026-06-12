# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/stlb_masks.h

## Purpose
This header provides bitfield definitions for the Goya second-level TLB block labeled `STLB`. The masks explain how software encodes cache invalidation requests, feature enables, AXI attribute policy, hop configuration, linked-list lookup masking, full-set invalidation, and SRAM initialization status.

## Important APIs/Data Structures
The API is the `STLB_*_SHIFT` and `STLB_*_MASK` macro family. Important packed structures include cache invalidation producer/index/base fields, `STLB_FEATURE_EN` bits for lookup, bypass, follower, trace, and caching behavior, AXI cache attribute fields, first/last hop configuration, linked-list enable/clear controls, invalidation-wide controls such as `INV_ALL_*`, page-size and set selectors, hit count, and SRAM init busy indicators.

## Control Flow
The implied control flow starts with feature and hop configuration during MMU bring-up, followed by invalidation commands when page tables or mappings change. The linked-list and invalidation producer/consumer fields suggest a hardware-managed queue or pipeline for cache invalidation operations, while the SRAM init bits imply a readiness check before the STLB is trusted.

## Dependencies
Address binding depends on `stlb_regs.h`. Functional dependency extends to the Goya MMU/page-table walker and any address-translation logic that relies on this second-level TLB. The macros also assume a caller that can safely perform read-modify-write packing with the provided masks.

## Integration Points
This mask set integrates with mapping updates, address-space teardown, context switching, and MMU performance tuning. The hop configuration and linked-list lookup fields tie it to a hierarchical page-table format, while AXI cache attribute fields tie STLB transactions to the SoC memory system.

## Risks
MMU invalidation logic is highly sensitive to exact bit placement. A wrong producer index, set mask, or base address could invalidate the wrong translations or leave stale entries active. Feature bits such as bypass and lookup enable are particularly dangerous because they can globally alter translation behavior.

## Test/Build Signals
Build-time signal is limited to correct macro expansion. Runtime confidence would come from successful invalidation/readback flows, expected hit-count changes, correct behavior when toggling bypass or lookup enable in controlled tests, and SRAM-init status reaching the non-busy state before translation traffic begins.
