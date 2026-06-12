# Research: sources/linux/include/linux/firewire.h

## Purpose
This header defines the core IEEE 1394/FireWire kernel bus, device, transaction, address-handler, descriptor, and isochronous streaming interfaces.

## Important APIs/Data Structures
Key structures include `fw_card`, `fw_device`, `fw_unit`, `fw_driver`, `fw_packet`, `fw_transaction`, `fw_address_handler`, `fw_descriptor`, `fw_iso_buffer`, and `fw_iso_context`. APIs include CSR iteration, card refcounting, device state helpers, address-handler registration, request/response sending, transaction cancellation/running, descriptor registration, bus reset scheduling, and isochronous buffer/context queue/start/stop/destroy helpers.

## Control Flow
Host-controller drivers expose a `fw_card`; devices and units bind through the FireWire bus; drivers issue asynchronous transactions via `fw_send_request()` or synchronous `fw_run_transaction()`. Address handlers receive inbound requests, and isochronous contexts queue packet descriptors then start/stop streaming.

## Dependencies
It depends on completion, device, DMA mapping, kref, list, mutex, spinlock, sysfs, timer, workqueue, and FireWire constants from `uapi/linux/firewire-constants.h`.

## Integration Points
FireWire host controller drivers, unit drivers, config ROM parsing, sysfs device model, DMA-backed iso buffers, transaction routing, and the global `fw_workqueue` integrate through this header.

## Risks
Generation numbers, transaction labels, DMA buffers, and bus reset ordering are subtle. Stale generation use or incomplete transaction cancellation can misaddress packets or leave callbacks racing teardown.

## Test/Build Signals
Build signals include FireWire core, host controller, and unit driver builds. Runtime signals include device enumeration, config ROM parsing, async read/write/lock transactions, bus reset recovery, and isochronous streaming tests.
