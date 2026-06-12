# Research: sources/linux/drivers/net/ethernet/chelsio/libcxgb/libcxgb_ppm.h

## Purpose
This header defines Chelsio PagePod Manager data structures, DDP tag formats, constants, inline tag helpers, and public PPM APIs for iSCSI Direct Data Placement.

## Important APIs/Data Structures
- `struct cxgbi_pagepod_hdr` and `struct cxgbi_pagepod` describe hardware pagepod entries.
- `struct cxgbi_task_tag_info` tracks a task's DDP mapping state.
- `struct cxgbi_tag_format` describes DDP/non-DDP tag bit layout, page-size order, masks, color bits, and reserved bits.
- `struct cxgbi_ppm_pool` and `struct cxgbi_ppm` model per-CPU and global pagepod allocation state.
- Inline helpers detect DDP tags, create/decode non-DDP tags, extract indexes, update software bits, clear pagepods, and check tag masks.

## Control Flow
Inline tag functions transform software and hardware tag formats according to `cxgbi_tag_format`. `cxgbi_tagmask_check()` computes masks and bit counts from a tagmask and logs the resulting layout. Public functions declared at the end perform allocation, release, initialization, and header construction in `libcxgb_ppm.c`.

## Dependencies
The header depends on Linux kernel types, bitmap/vmalloc/list/debugfs/netdevice/skbuff/scatterlist headers, and Chelsio consumers honoring the documented tag layout.

## Integration Points
Chelsio storage offload code uses this header to reserve pagepods and pass DDP tags through protocol fields. The tag helpers are part of the ABI between host driver bookkeeping and adapter pagepod memory.

## Risks
Tag bit manipulation is subtle. `cxgbi_ppm_ddp_tag_update_sw_bits()` must preserve reserved/hardware bits while injecting software bits. Page selector bits share the top of the 32-bit tag. Any mismatch between `tagmask`, `base_idx`, and hardware pagepod range can produce invalid DDP placement.

## Test/Build Signals
Unit-level validation should check tag creation/decoding, DDP index extraction, non-DDP round trips, oversized software-bit rejection, page-size index lookup, and pagepod header encoding.
