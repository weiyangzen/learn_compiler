# Research: sources/linux/drivers/ps3/vuart.h

## Purpose
`vuart.h` declares the PS3 virtual UART interface used by PS3 platform drivers such as AV and sys-manager transports. It defines the VUART port driver wrapper, work item adapter, statistics, trigger configuration, data I/O, and interrupt control entry points.

## Important APIs/Data Structures
- `struct ps3_vuart_stats` records byte and interrupt counters.
- `struct ps3_vuart_work` embeds a work item, trigger value, and owning `ps3_system_bus_device` for delayed/event work callbacks.
- `struct ps3_vuart_port_driver` wraps `struct ps3_system_bus_driver` and provides VUART-specific `probe`, `remove`, `shutdown`, and `work` callbacks.
- Inline helpers convert system bus devices/work items back to VUART driver/device containers.
- Declared APIs include driver register/unregister, `ps3_vuart_write()`, `ps3_vuart_read()`, async read/cancel/clear helpers, trigger get/set, and TX/RX/disconnect interrupt enable/disable helpers.

## Control Flow
VUART client drivers register a `ps3_vuart_port_driver`, receive probe callbacks for matching PS3 system bus devices, and use synchronous or async read/write helpers to exchange backend packets. Interrupt triggers can be configured and enabled for TX, RX, and disconnect events, with queued work carrying the device pointer back into the client callback.

## Dependencies
The header depends on `asm/ps3.h` for PS3 system bus definitions and on Linux workqueue/container macros through included platform headers. Implementations live in the PS3 VUART driver source outside this work item.

## Integration Points
`ps3av.c` includes this header for AV backend packet transport. Other PS3 VUART clients can use the same driver-registration and interrupt-control interface to communicate with hypervisor-provided virtual UART ports.

## Risks
The inline conversion helper uses `BUG_ON(!sbd)`, so misuse can panic. The API exposes raw byte-oriented reads/writes; packet framing and timeout behavior are caller responsibilities. Async read and interrupt control require careful pairing to avoid stale RX bytes or work after device removal.

## Test/Build Signals
Build signals are successful compilation of VUART clients against the declared prototypes. Runtime signals include matching probe/remove callbacks, increasing stats counters, correct trigger values from get/set, successful synchronous I/O, and no workqueue callbacks after unregister.
