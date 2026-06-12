# Research: sources/linux/tools/testing/vma/linux/mmzone.h

## Purpose
Supplies a minimal `<linux/mmzone.h>` replacement for VMA userspace tests.

## Important APIs/Data Structures
Defines zone/pageblock constants, `enum zone_type`, `struct zone`, `struct pglist_data`, and macros such as `for_each_online_pgdat`, `MAX_NR_ZONES`, `MAX_PAGE_ORDER`, `pageblock_order`, and pageblock alignment helpers.

## Control Flow
Kernel MM code includes this header and receives enough memory-zone definitions to compile, but no real NUMA/zone iteration is modeled.

## Dependencies
Depends on `linux/atomic.h` for referenced atomic types.

## Integration Points
Supports included VMA/MM code that expects mmzone definitions.

## Risks
Zone and pageblock behavior is heavily simplified and should not be used to validate allocator or NUMA behavior.

## Test/Build Signals
VMA harness compilation validates the minimal definitions.
