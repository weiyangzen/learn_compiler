# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/stlb_regs.h

## Purpose
This header defines the MMIO offsets for the Goya second-level TLB block. It is a compact address map for translation-cache invalidation, feature enablement, lookup topology, and STLB-local SRAM initialization.

## Important APIs/Data Structures
The `mmSTLB_*` namespace contains a small but dense control surface: cache invalidation request and base registers, `STLB_FEATURE_EN`, AXI cache attribute control, hop configuration, linked-list lookup mask and enable registers, full invalidation start/set controls, page-size and set selectors, invalidation consumer index and hit count, and the `SRAM_INIT` status/control register.

## Control Flow
The register ordering suggests a predictable lifecycle. Initialization code sets feature bits, AXI attributes, and hop configuration, then confirms SRAM readiness. Runtime MMU maintenance uses the invalidation registers to target all entries or selected sets/pages, with consumer index and hit count acting as progress or effect indicators.

## Dependencies
Bit-level manipulation depends on `stlb_masks.h`. The block also depends on the system MMU, page-table walk format, and address spaces that feed it with translation requests.

## Integration Points
This block integrates directly with context management and page-table invalidation code. The hop and linked-list registers suggest it is aware of the page-table format used by Goya, while AXI cache controls integrate it with the memory fabric used for translation lookups and invalidation traffic.

## Risks
Because the register bank is small, higher-level code may be tempted to issue broad writes rather than precise field updates. That would be unsafe here: bypass, lookup enable, and full invalidation controls can radically change MMU behavior. Polling logic also needs to interpret producer/consumer style registers correctly to avoid assuming invalidation completed early.

## Test/Build Signals
Compilation only verifies symbol presence. Runtime signals include correct STLB invalidation effects during mapping changes, sensible hit-count behavior, stable translation when feature bits are enabled, and SRAM initialization settling before any page-translation traffic is allowed.
