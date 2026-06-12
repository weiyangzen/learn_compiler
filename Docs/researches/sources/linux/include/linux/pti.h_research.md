# Research: sources/linux/include/linux/pti.h

## Purpose
Provides a common include for Page Table Isolation initialization and finalization hooks.

## Important APIs/Data Structures
The APIs are `pti_init()` and `pti_finalize()`. No data structures are defined.

## Control Flow
With `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`, the header includes architecture PTI definitions. Otherwise both functions are no-op inline stubs.

## Dependencies
Depends on `asm/pti.h` only when PTI mitigation is enabled.

## Integration Points
Architecture boot and memory-management initialization code can call PTI hooks unconditionally.

## Risks
Security-sensitive builds must ensure the Kconfig symbol and architecture implementation are correctly selected. Stubs intentionally do nothing when mitigation is absent.

## Test/Build Signals
Builds with and without `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`; boot tests should confirm PTI setup on affected architectures.
