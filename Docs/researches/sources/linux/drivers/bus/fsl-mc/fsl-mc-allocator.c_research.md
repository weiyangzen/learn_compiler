# Research: sources/linux/drivers/bus/fsl-mc/fsl-mc-allocator.c
## Purpose
This file implements the resource allocator for the fsl-mc bus. It turns allocatable MC objects (`dpbp`, `dpcon`, `dpmcp`) and preallocated MSI interrupts into managed resource pools so functional DPAA2 devices can claim and later return the resources they need.

## Important APIs/Data Structures
The key abstractions are `struct fsl_mc_resource_pool`, `struct fsl_mc_resource`, `struct fsl_mc_device_irq`, and `struct fsl_mc_bus`. File-local helpers `fsl_mc_is_allocatable()`, `fsl_mc_resource_pool_add_device()`, `fsl_mc_resource_pool_remove_device()`, and `object_type_to_pool_type()` maintain pool membership for allocatable MC objects.

Public APIs include `fsl_mc_resource_allocate()`, `fsl_mc_resource_free()`, `fsl_mc_object_allocate()`, `fsl_mc_object_free()`, `fsl_mc_populate_irq_pool()`, `fsl_mc_cleanup_irq_pool()`, `fsl_mc_allocate_irqs()`, `fsl_mc_free_irqs()`, and `fsl_mc_init_all_resource_pools()`. The file also registers an `fsl_mc_allocator_driver` that binds to allocatable object types and inserts them into the appropriate pools.

## Control Flow
During container scanning, allocatable child devices bind to `fsl_mc_allocator_driver`, whose probe callback maps the object's type string to a pool type and adds a newly created `struct fsl_mc_resource` to the bus's free list. Removal does the reverse, but only if the resource is not currently allocated.

Functional device drivers request resources through `fsl_mc_object_allocate()` or `fsl_mc_allocate_irqs()`. `fsl_mc_object_allocate()` takes a free resource from the requested pool, returns the associated allocatable `fsl_mc_device`, and creates a device link from consumer to resource. `fsl_mc_allocate_irqs()` draws the required number of IRQ resources from the bus IRQ pool and associates them with the consumer device.

IRQ pools are special because they are synthesized rather than discovered. `fsl_mc_populate_irq_pool()` allocates a block of MSI interrupts from the ITS domain, wraps each one in an `fsl_mc_device_irq` resource, and seeds the IRQ pool free list. `fsl_mc_cleanup_irq_pool()` only tears the pool down when all IRQs have been returned.

`fsl_mc_init_all_resource_pools()` is the pool bootstrap step used when a DPRC is first scanned.

## Dependencies
The file depends on the fsl-mc private bus structures, Linux MSI support, devres allocation helpers, device links, and the MSI-domain helpers in the rest of the fsl-mc subsystem. It assumes the DPRC driver has already initialized the pool array and, for IRQ allocation, attached an MSI domain and pre-populated IRQ resources.

## Integration Points
This allocator is the glue between the topology scanner in `dprc-driver.c` and the consumers of DPAA2 resources. Allocatable MC objects are intentionally probed first so they are available in pools before functional drivers run. The IRQ-pool logic also integrates with the DPRC driver's interrupt-domain setup and teardown.

## Risks
Pool accounting correctness is central. The file tracks `max_count`, `free_count`, list membership, and resource ownership manually under per-pool mutexes. A mismatch can leak objects, double-free resources, or prevent device removal because an object still appears allocated.

Another subtle risk is that `fsl_mc_object_free()` only returns the resource to the pool and clears `consumer_link`; it assumes the higher-level device and link lifecycle remains coherent. Misordered consumer teardown elsewhere in the subsystem could therefore leave dangling expectations around allocatable objects.

## Test/Build Signals
Build signals are the registered allocator driver and exported pool APIs. Runtime signals include allocatable objects binding to `fsl_mc_allocator`, nonzero free counts in pools after container scan, successful resource allocation by functional drivers, and clean IRQ-pool teardown only when all IRQ resources are returned. Errors such as `No more resources of type ... left` or `Device ... cannot be removed from resource pool` are high-value diagnostics.
