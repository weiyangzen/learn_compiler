# Research: sources/linux/include/uapi/linux/virtio_mem.h

## Purpose
Defines the virtio-mem hotplug ABI for dynamically plugging, unplugging, and querying memory blocks in a dedicated physical address region. The header documents the request and response contract exposed to guests and device models.

## Important APIs/data structures
Feature bits cover ACPI PXM, inaccessible unplugged memory, and persistent suspend. Request types include plug, unplug, unplug-all, state query, and usable-region query. `struct virtio_mem_config` carries region address, usable size, block size, node information, and plugged-size state; request/response structs carry addresses, sizes, and status values.

## Control flow
After feature negotiation, a driver reads the memory region configuration, sends plug or unplug requests for block-aligned ranges, queries block state as needed, and updates memory hotplug state based on response codes.

## Dependencies
It includes `linux/types.h`, `linux/virtio_types.h`, `linux/virtio_ids.h`, and `linux/virtio_config.h`.

## Integration points
Used by virtio memory balloon/hotplug drivers, memory management, NUMA reporting, suspend/resume handling, and virtual machine monitors implementing virtio-mem devices.

## Risks
Alignment, block-size, and endianness mistakes can expose unavailable memory or lose plugged-state accounting. Persistent suspend and inaccessible unplugged memory features affect migration and resume correctness.

## Test/build signals
Useful runtime signals include hotplug/unplug stress tests, state query validation, NUMA/PXM reporting, migration or suspend tests, and guest memory onlining/offlining checks.
