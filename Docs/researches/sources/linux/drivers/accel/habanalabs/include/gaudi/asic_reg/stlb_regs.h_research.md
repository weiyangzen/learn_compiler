# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/stlb_regs.h

## Purpose
This header defines the generated MMIO register map for the Gaudi `STLB` block. Compared with the `SIF_RTR_CTRL_*` headers, it represents a different hardware subsystem centered on cache invalidation, feature enablement, hop configuration, lookup masks, memory-cache control, threshold tuning, and interrupt masking for what appears to be a shared or second-level translation/cache structure.

## Important APIs/data structures
The file contains only address macros.

Major register groups:
- `mmSTLB_CACHE_INV`, `mmSTLB_CACHE_INV_BASE_39_8`, `mmSTLB_CACHE_INV_BASE_49_40`: targeted cache invalidation trigger plus split base-address fields.
- `mmSTLB_STLB_FEATURE_EN`, `mmSTLB_STLB_AXI_CACHE`, `mmSTLB_HOP_CONFIGURATION`: top-level feature and path/cache-behavior controls.
- `mmSTLB_LINK_LIST_LOOKUP_MASK_49_32`, `mmSTLB_LINK_LIST_LOOKUP_MASK_31_0`, `mmSTLB_LINK_LIST`: linked-list or lookup-filter configuration.
- `mmSTLB_INV_ALL_START`, `mmSTLB_INV_ALL_SET`, `mmSTLB_INV_PS`, `mmSTLB_INV_CONSUMER_INDEX`, `mmSTLB_INV_HIT_COUNT`, `mmSTLB_INV_SET`: invalidation engine control/status registers.
- `mmSTLB_SRAM_INIT`: SRAM initialization trigger or state register.
- `mmSTLB_MEM_CACHE_INVALIDATION`, `mmSTLB_MEM_CACHE_INV_STATUS`, `mmSTLB_MEM_CACHE_BASE_38_7`, `mmSTLB_MEM_CACHE_BASE_49_39`, `mmSTLB_MEM_CACHE_CONFIG`: memory-cache invalidation/configuration path with split base-address fields.
- `mmSTLB_SET_THRESHOLD_HOP0..4`: threshold tuning per hop depth or stage.
- `mmSTLB_MULTI_HIT_INTERRUPT_CLR`, `mmSTLB_MULTI_HIT_INTERRUPT_MASK`: interrupt management for multi-hit conditions.
- `mmSTLB_MEM_L0_CACHE_CFG`, `mmSTLB_MEM_READ_ARPROT`: lower-level cache and AXI read-protection attributes.

## Control flow
There is no code flow in the header, but the register names imply several operational sequences:
1. Initialize SRAM or enable STLB features during block bring-up.
2. Configure cache/AXI/hop behavior and lookup masks.
3. For targeted invalidation, write split base-address registers and then trigger `CACHE_INV`.
4. For broad invalidation, use `INV_ALL_*` or `MEM_CACHE_INVALIDATION`, then poll status or counters such as `INV_HIT_COUNT` and `MEM_CACHE_INV_STATUS`.
5. Tune per-hop thresholds and interrupt masks during performance or reliability adjustments.

Any polling, timeout handling, and required memory barriers must be implemented externally.

## Dependencies
- C preprocessor support only at compile time.
- Hardware dependency on the STLB block existing at the `0xC12010` register region.
- Software dependency on external driver code that knows field encodings and when these operations are safe relative to MMU, DMA, or cache activity.

## Integration points
- Included by low-level Gaudi driver code that manages translation/cache invalidation or memory lookup policy.
- Likely participates in MMU/TLB management flows, cache-coherency maintenance, and error/interrupt handling.
- Can interact with firmware-assisted bring-up, memory-management code, and debug or recovery sequences that need deterministic invalidation behavior.

## Risks
- Invalidation and cache-control registers are inherently side-effectful; probing or writing them casually can disrupt address translation or cache residency.
- Split high/low base-address registers create a correctness risk if callers fail to program both halves consistently.
- Multi-hit interrupt controls suggest error paths that may need strict clear/mask ordering to avoid lost or repeated events.
- Without field definitions, threshold, hop, and AXI-protection settings are easy to misprogram.
- As an auto-generated file, its correctness depends on the upstream register database and generator.

## Test/build signals
- Build signal: the header is syntactically trivial and should include cleanly anywhere in the driver.
- Structural signal: tightly packed addresses within one `STLB` region indicate a coherent hardware block rather than scattered constants.
- Runtime signal: useful validation would come from hardware tests covering targeted invalidation, global invalidation completion, status polling, interrupt behavior, and cache-related regression checks under active memory traffic.
