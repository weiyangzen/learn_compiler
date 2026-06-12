# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_vnic.c

## Purpose
This file manages Cisco usNIC virtual NIC resources discovered through the underlying `vnic_dev` layer. It maps PCI BARs, registers the virtual NIC device, inventories WQ/RQ/CQ/interrupt resources, allocates resource chunks to owners, and releases everything during teardown.

## Important APIs/Data Structures
`struct usnic_vnic` holds the `vnic_dev`, PCI BAR metadata, per-resource chunks, and `res_lock`. Public routines include `usnic_vnic_alloc()`, `usnic_vnic_free()`, `usnic_vnic_get_resources()`, `usnic_vnic_put_resources()`, count/query helpers, spec helpers, dump helpers, and PCI/BAR accessors. Resource types are converted to `enum vnic_res_type` through the X-macro table shared with the header.

## Control Flow
Allocation verifies the PCI function is enabled, allocates `struct usnic_vnic`, initializes locking, maps all MMIO BARs, registers the `vnic_dev`, then allocates one resource chunk for each usNIC resource type. `get_resources()` checks availability, allocates a returned chunk, marks free resources with the caller's owner pointer under the spinlock, and decrements free counts. `put_resources()` clears ownership, restores free counts, and frees the returned chunk wrapper. Freeing reverses discovery by freeing chunks, unregistering `vnic_dev`, unmapping BARs, and freeing the wrapper.

## Dependencies
It depends on Linux PCI APIs, `vnic_dev`/`vnic_resource` helpers, usNIC logging, allocation helpers, and `usnic_vnic.h`.

## Integration Points
Higher usNIC QP/group code uses resource chunks to reserve hardware queues, CQs, and interrupt controls. Debug/sysfs code can call the dump APIs with callbacks to append owner-specific columns and rows.

## Risks
Resource ownership is pointer-based and must be paired exactly with `put_resources()`. `usnic_vnic_res_spec_satisfied()` compares indexed resource entries and appears sensitive to resource array ordering. BAR cleanup stops on the first unmapped BAR in the error path, so unusual sparse BAR mappings need careful review.

## Test/Build Signals
Build coverage comes from the usNIC hardware driver. Useful runtime signals are successful PCI probe, correct resource counts from `vnic_dev_get_res_count()`, no leaks after repeated get/put cycles, and dump output showing free/in-use transitions.
