# Research: sources/linux/drivers/firewire/core.h

## Purpose
This private FireWire core header shares internal contracts among card management, character device access, device discovery, isochronous I/O, topology handling, and transaction logic. It defines low-level constants, callback tables, node structures, helper predicates, and cross-file function prototypes.

## Important APIs/Data Structures
`struct fw_card_driver` is the central hardware-driver callback table for enabling/disabling cards, PHY access, CSR access, async send/cancel, physical DMA authorization, and isochronous context operations. `struct fw_node` represents a topology node with IDs, link/speed/path metadata, a kref, ports, and associated `fw_device`. The header declares `fw_device_ops`, `fw_workqueue` users, topology callbacks, transaction handlers, iso buffer helpers, and card lifecycle APIs. Inline helpers include `fw_device_get/put()`, `fw_node_get/put()`, `is_next_generation()`, tcode predicates, cycle-time conversion, `is_ping_packet()`, and `is_in_fcp_region()`.

## Control Flow
There is no standalone execution, but the declared flow is layered: controller drivers initialize and add cards, bus reset handling creates/updates nodes, device discovery creates devices and units, transaction code handles async packets, cdev exposes userspace access, and iso code delegates DMA/context operations through the card driver.

## Dependencies
It depends on core kernel types for devices, DMA, file operations, lists, xarrays, rwsems, slabs, and reference counting. Public FireWire structures and constants come from `<linux/firewire.h>` and `<linux/firewire-constants.h>` in implementation files that include this header.

## Integration Points
Every core `.c` file in this group includes this header. OHCI and other card drivers implement `struct fw_card_driver`, call `fw_card_initialize()`/`fw_card_add()`, and invoke packet/bus reset entry points. The character device and transaction layers share the region and request-response helpers declared here.

## Risks
This is a private ABI across core files, so callback signature changes require coordinated edits across drivers. `struct fw_node` embeds variable-length ports and uses kref lifecycle; misuse can become use-after-free during bus resets. Generation/node ID ordering relies on memory barriers documented in implementation files. The `is_in_fcp_region()` helper adds `offset + length`, which should be considered for overflow-sensitive address validation.

## Test/Build Signals
The header is exercised by building `firewire-core.o` and controller drivers. KUnit packet/self-ID tests indirectly verify helper contracts, while runtime bus-reset, async transaction, cdev, and iso paths validate the callback table expectations.
