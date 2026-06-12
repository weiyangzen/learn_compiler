# Research: sources/linux/drivers/gpu/drm/imagination/pvr_cccb.c

## Purpose
This file implements PowerVR client CCBs, which hold per-context command streams consumed by firmware. It handles CCCB allocation, command packing with headers and padding, space checks, and KCCB kicks that notify firmware about updated client write offsets.

## Important APIs/data structures
`pvr_cccb_init()` and `pvr_cccb_fini()` manage firmware objects for CCCB control and data. `pvr_cccb_cmdseq_fits()` checks current ring space. `pvr_cccb_write_command_with_header()` writes command headers and aligned payloads, inserting padding when wrapping. `pvr_cccb_send_kccb_kick()` and `pvr_cccb_send_kccb_combined_kick()` submit firmware KCCB kick commands. `fill_cmd_kick_data()` populates context addresses, write offsets, wrap masks, and optional cleanup-control addresses.

## Control flow
Initialization maps an uncached control block and data buffer, initializes offsets and wrap mask, and records firmware addresses. Submission code first verifies a command sequence can fit, writes commands and padding into the CCCB, then uses a write memory barrier before sending a KCCB kick through a pre-reserved slot. Combined geometry/fragment kicks fill two kick-data structures and omit duplicate cleanup resources for partial-render fragment kicks.

## Dependencies
The file depends on PowerVR firmware interface definitions, firmware object helpers, KCCB APIs, HWRT cleanup state objects, GEM/firmware address helpers, and Linux alignment/memory-barrier primitives.

## Integration points
Queues and job submission use CCCBs to pass context-local command streams, while KCCB communication wakes firmware to process those streams.

## Risks
Ring wrapping requires correct padding command sizes. The implementation is intentionally not internally locked and relies on DRM scheduler serialization. Missing the memory barrier before the KCCB kick can let firmware see stale command contents.

## Test/build signals
Runtime signals include successful command submission, no CCCB space WARNs, correct geometry/fragment combined kicks, and firmware consuming client queues without corruption.
