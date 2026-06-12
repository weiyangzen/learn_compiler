# Research: sources/linux/drivers/misc/mei/client.h

## Purpose
This header declares internal MEI client-management APIs shared between the MEI core, bus layer, interrupt paths, and file operations.

## Important APIs/Data Structures
It exposes firmware-client reference/list helpers (`mei_me_cl_*`), host-client allocation/linking, callback allocation/flushing, read/write/connect/disconnect operations, notification helpers, all-client disconnect, and client DMA map/unmap functions. Inline helpers read firmware client properties such as UUID, version, max connections, fixed address, vtag support, and max message length.

## Control Flow
The header does not execute code beyond inline accessors. It defines the expected lifecycle: firmware clients are enumerated and reference-counted; host clients are linked, connected to a firmware client, used for I/O, disconnected, queues flushed, and unlinked.

## Dependencies
It depends on `linux/mei.h`, poll types, kernel types, and `mei_dev.h` for core structure definitions.

## Integration Points
`client.c` implements the declarations. `bus.c` uses them to back `mei_cldev_*` APIs. Debugfs uses the property helpers to print client state. Interrupt/HBM code uses IRQ-specific connect/write/notify/DMA operations.

## Risks
Many functions require the caller to hold `dev->device_lock` or `dev->me_clients_rwsem`, as documented in implementation comments rather than enforced by types. Misusing inline accessors on unconnected clients can dereference `me_cl` unexpectedly.

## Test/Build Signals
Compile failures reveal signature drift between MEI subsystems. Runtime issues from this contract usually appear as connection state warnings, queue leaks, or invalid client IDs in debug logs.
