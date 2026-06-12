# Research: sources/linux/include/linux/greybus/hd.h

## Purpose
This header defines the Greybus host-device abstraction, the AP-side transport endpoint that owns CPorts, modules, connections, and host-controller callbacks.

## Important APIs/Data Structures
`struct gb_hd_driver` supplies host-controller operations for CPort allocation, release, enable, disable, connected, flush, shutdown, quiesce, clear, message send/cancel, latency tags, and raw output. `struct gb_host_device` embeds a device, bus id, driver pointer, module and connection lists, CPort ID map, CPort count, maximum buffer size, SVC pointer, and aligned private data.

## Control Flow
A host controller calls `gb_hd_create()`, adds the host with `gb_hd_add()`, reserves or allocates CPorts as connections are created, sends messages through `message_send`, and tears down via shutdown/delete/put. Core init and exit functions register or unregister host-device support.

## Dependencies
The header depends on the device model, ID allocator usage through `ida`, Greybus messages, SVC, and host-controller transport implementations.

## Integration Points
Connections point back to `gb_host_device`, SVC is attached through `hd->svc`, and host controller drivers implement the hardware-specific CPort and message operations behind the Greybus core.

## Risks
CPort allocation must stay consistent with `num_cports` and reserved IDs. Buffer size limits affect operation payload size. Message cancellation and shutdown paths must handle in-flight operations without use-after-free.

## Test/Build Signals
Build signals include host-controller driver implementations. Runtime signals include host device registration, CPort allocation/release balance, successful message send/cancel callbacks, SVC creation, and clean shutdown with active connections.
