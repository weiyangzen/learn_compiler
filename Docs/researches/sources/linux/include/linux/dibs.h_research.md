# Research: sources/linux/include/linux/dibs.h

## Purpose
This header defines DIBS, Direct Internal Buffer Sharing, a framework for devices on the same hardware fabric to communicate through Direct Memory Buffers. It abstracts fabric-specific DIBS device drivers from clients that register buffers and send data.

## Important APIs/Data Structures
`struct dibs_dmb` describes a buffer token, remote GID, CPU and DMA addresses, length, index, and deprecated VLAN fields. `struct dibs_event` carries fabric, device, software, or buffer events. `struct dibs_client_ops` provides client callbacks for device add/remove, DMB IRQ signaling, and event handling. `struct dibs_dev_ops` provides fabric ID lookup, remote GID query, DMB registration, synchronous `move_data()`, optional VLAN support, optional software events, and optional mmap-style remote DMB attachment.

## Control Flow
Clients call `dibs_register_client()`, receive `add_dev()` for existing devices, register DMBs through device ops, and receive IRQ/event callbacks. Device drivers allocate `struct dibs_dev` with `dibs_dev_alloc()`, fill `ops`, `gid`, and private data, then call `dibs_dev_add()`; removal uses `dibs_dev_del()`, which notifies clients and stops new callbacks.

## Dependencies
The header depends on `linux/device.h`, UUID handling, DMA addresses, spinlocks, and list management. It also relies on fabric drivers to enforce token and remote-device access control.

## Integration Points
It is a framework contract between DIBS clients and low-level fabric providers. Client-private state is indexed by `struct dibs_client.id` using `dibs_set_priv()` and `dibs_get_priv()`.

## Risks
Remote access is physical-memory based, so token/GID authorization bugs can expose memory across systems. IRQ-context callbacks must not sleep. Deprecated VLAN fields and the documented confusing `attach_dmb()` parameter usage are compatibility hazards.

## Test/Build Signals
Build coverage should compile both clients and providers. Runtime tests should cover client registration replay, DMB register/unregister, synchronous `move_data()` with and without signaling, loopback fabric behavior, event delivery, and teardown while callbacks are active.
