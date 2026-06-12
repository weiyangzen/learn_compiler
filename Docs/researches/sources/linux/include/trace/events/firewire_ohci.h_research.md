# Research: sources/linux/include/trace/events/firewire_ohci.h

## Purpose
This header defines the `firewire_ohci` trace system for OHCI-specific FireWire controller events. It currently traces interrupt event bitmasks and self-ID completion packets from the OHCI receive buffer.

## Important APIs/data structures
The `irqs` tracepoint accepts a card index and OHCI interrupt-event register bits, printing names such as `selfIDComplete`, request/response packet events, isochronous RX/TX, posted-write errors, cycle errors, register access failures, unrecoverable errors, and bus reset. The `self_id_complete` tracepoint accepts a card index, SelfIDCount register value, a little-endian self-ID receive buffer, and a big-endian header quirk flag.

## Control flow
`irqs` directly stores card index and event bits, then formats the bitmask with `__print_flags`. `self_id_complete` sizes a dynamic array with `ohci1394_self_id_count_get_size(reg)`, converts each quadlet through `cond_le32_to_cpu()` according to the quirk flag, and prints error status, generation at reset, generation at completion, timestamp, and packet data excluding the first metadata quadlet.

## Dependencies
The header includes `<linux/tracepoint.h>` but relies on macros and helper functions defined in `drivers/firewire/ohci.c`, including OHCI1394 register masks, interrupt bits, self-ID size helpers, and endian conversion helpers. This makes include context important.

## Integration points
The events integrate with the OHCI FireWire host controller driver interrupt and bus-reset/self-ID completion paths. They complement the generic `firewire` trace system with controller-register-level state.

## Risks
Because several macros are defined in the driver C file rather than this header, refactoring OHCI constants can break trace compilation. `self_id_complete` assumes the register-derived size matches the supplied receive buffer. Packet data and card indexes can produce high trace volume during reset storms or heavy bus activity.

## Test/build signals
Build the OHCI FireWire driver with tracepoints enabled to validate the driver-local macro dependencies. Runtime signals include enabling `firewire_ohci:*`, generating interrupts through packet traffic, triggering bus reset/self-ID completion, and verifying decoded generation, timestamp, error flag, and packet arrays.
