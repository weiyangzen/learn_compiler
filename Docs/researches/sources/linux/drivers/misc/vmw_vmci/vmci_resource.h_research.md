# Research: sources/linux/drivers/misc/vmw_vmci/vmci_resource.h

## Purpose
`vmci_resource.h` defines the shared VMCI resource registry abstraction used for datagram, doorbell, and queue-pair handles.

## Important APIs/Data Structures
- `enum vmci_resource_type` distinguishes API, group, datagram, doorbell, guest queue-pair, host queue-pair, or wildcard resource lookups.
- `struct vmci_resource` stores handle, type, hash node, `kref`, and a completion used to wait for final release.
- Declared functions add, remove, look up, get, put, and retrieve handles for resources.

## Control Flow
The header establishes the lifetime contract: containers embed `struct vmci_resource`, register it with a handle/type, obtain references on lookup, remove it before freeing the container, and wait for reference drain through the implementation.

## Dependencies
It includes VMCI definitions/types and `vmci_context.h`. The implementation depends on Linux RCU, hash, kref, and completion primitives.

## Integration Points
- Datagram, doorbell, and queue-pair modules embed `struct vmci_resource`.
- Delayed work paths in datagram and doorbell modules hold resource references to keep containers alive.
- Host and context cleanup depend on resource removal to synchronize with concurrent lookups.

## Risks
- Container lifetime is only safe if callers remove the resource before freeing the outer structure.
- Resource type values are part of cross-module lookup semantics; changing them affects all users.
- Header inclusion of `vmci_context.h` broadens dependencies and can introduce compile coupling.

## Test/Build Signals
- Build validates all embedding modules against the resource layout.
- Runtime tests should stress lookup/removal/reference drain across datagram, doorbell, and queue-pair resources.
