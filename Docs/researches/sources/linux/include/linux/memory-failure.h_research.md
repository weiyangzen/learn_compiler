# Research: sources/linux/include/linux/memory-failure.h

## Purpose
Declares registration for PFN address spaces used by memory-failure handling to map hardware-poison PFNs back to address spaces and VMAs.

## Important APIs/Data Structures
- `struct pfn_address_space` embeds an interval tree node, associated `address_space`, and `pfn_to_vma_pgoff()` callback.
- `register_pfn_address_space()` and `unregister_pfn_address_space()` manage participation in memory-failure lookup when enabled.

## Control Flow
A subsystem registers a PFN range/address-space mapping. On memory failure, MM code can use the interval tree and callback to translate a poisoned PFN into a VMA page offset for recovery or notification. Disabled `CONFIG_MEMORY_FAILURE` builds return `-EOPNOTSUPP` and no-op unregister.

## Dependencies
Includes interval tree support and relies on `address_space`, `vm_area_struct`, `pgoff_t`, and PFN concepts from MM headers.

## Integration Points
Connects device or special memory mappings with generic hardware memory failure recovery. The callback lets nonstandard PFN layouts participate in process mapping identification.

## Risks
Incorrect PFN-to-offset translation can signal or unmap the wrong userspace page. Interval ranges must match actual mapped PFNs and be unregistered before backing objects disappear. Disabled stubs require callers to handle unsupported registration.

## Test/Build Signals
Build signals include `CONFIG_MEMORY_FAILURE`. Runtime validation should cover registration collisions, PFN lookup, callback translation, unregister lifetime, and disabled-config `-EOPNOTSUPP` handling.
