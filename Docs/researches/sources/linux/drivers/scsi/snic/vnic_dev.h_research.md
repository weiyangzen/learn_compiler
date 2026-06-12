# Research: sources/linux/drivers/scsi/snic/vnic_dev.h

## Purpose
This header declares the vNIC device abstraction, DMA ring structure, BAR resource wrapper, interrupt-mode enum, MMIO 64-bit helpers, and public vNIC lifecycle/resource APIs.

## Important APIs/Data Structures
Important types are `enum vnic_dev_intr_mode`, `struct vnic_dev_bar`, and `struct vnic_dev_ring`. The header declares resource lookup, descriptor-ring allocation/free, devcmd execution, firmware info, spec reads, stats, notify, link status, open/init/enable/disable/close, discovery, interrupt mode, unregister, and command initialization functions.

## Control Flow
There is no standalone control flow. Callers typically map BAR0, call `svnic_dev_alloc_discover()`, initialize devcmd via `svnic_dev_cmd_init()`, use lifecycle commands, allocate queue rings, then call `svnic_dev_unregister()` during teardown.

## Dependencies
The header depends on `vnic_resource.h` and `vnic_devcmd.h`. It provides fallback `readq()`/`writeq()` implementations for platforms lacking native helpers.

## Integration Points
This is included by most `snic` resource, interrupt, CQ, and control files. It hides the private `struct vnic_dev` layout from callers while exposing the device handle.

## Risks
The fallback `readq()`/`writeq()` assumes little-endian low/high 32-bit register ordering. API users must not dereference opaque `struct vnic_dev`; lifecycle must go through declared functions.

## Test/Build Signals
Build validates prototypes against `vnic_dev.c`. Runtime signals include correct resource pointer lookup, descriptor ring alignment, and lifecycle command success across probe/remove.
