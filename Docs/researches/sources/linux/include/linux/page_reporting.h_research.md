# Research: sources/linux/include/linux/page_reporting.h

## Purpose
Declares page reporting device registration for returning free page information to a hypervisor or backend.

## Important APIs/data structures
`struct page_reporting_dev_info` stores reporting callbacks, device data, scatterlist capacity, and order preference constants such as `PAGE_REPORTING_CAPACITY` and `PAGE_REPORTING_ORDER_UNSPECIFIED`. APIs are `page_reporting_register` and `page_reporting_unregister`.

## Control flow
A backend registers reporting capabilities; the page reporting core batches free pages into scatterlists and calls the provider so unused memory can be reported, then unregisters the device on teardown.

## Dependencies
Depends on free page management, scatterlist-like batching in the implementation, and virtualization/balloon backends that consume reported pages.

## Integration points
Integrates the buddy allocator's free-page reporting with virtio-balloon or similar host-memory optimization devices.

## Risks
Callbacks must not report pages that are no longer free, and unregister must synchronize against in-flight reporting. Capacity/order preferences affect batching and latency.

## Test/build signals
Build signals are backend drivers compiling with the registration API. Runtime signals include successful registration, reported page batches, and no page state corruption after reporting.
