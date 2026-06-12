# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.h

## Purpose
Declares Atlantic hardware utility functions and small convenience macros used by hardware and NIC layers.

## Important APIs/Data Structures
Macros include `LODWORD`, `HIDWORD`, `AQ_HW_SLEEP`, `aq_pr_err`, and `aq_pr_trace`. The header forward-declares `struct aq_hw_s` and declares register bit/read/write helpers, 64-bit register helpers, descriptor-cache invalidation, flag-to-errno conversion, and traffic-class queue helpers.

## Control Flow
No executable flow. Consumers call these helpers to centralize MMIO access and hardware error handling.

## Dependencies
Includes `aq_common.h`, which supplies the driver name and common kernel/network definitions. The implementations depend on `aq_hw_s` fields declared in `aq_hw.h`.

## Integration Points
Included by `aq_main.c`, hardware implementation files, and utility code that needs consistent register access. Logging macros prefix messages with the Atlantic driver name.

## Risks
`AQ_HW_SLEEP` maps to `mdelay`, so callers using it in inappropriate contexts can busy-wait. Register helper signatures expose raw addresses and masks; incorrect constants remain possible at call sites.

## Test/Build Signals
Compilation of hardware layers validates declarations. Runtime tests should cover register access on both 64-bit and split 64-bit hardware, unplug detection, and TC queue mapping.
