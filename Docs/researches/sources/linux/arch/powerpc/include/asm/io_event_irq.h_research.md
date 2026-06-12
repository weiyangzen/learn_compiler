# Research: sources/linux/arch/powerpc/include/asm/io_event_irq.h

## Purpose
Defines the data format and notifier entry point for pSeries I/O event interrupts. It models firmware-delivered error and topology events associated with I/O fabrics and service processors.

## Important APIs/Data Structures
- `PSERIES_IOEI_*` constants classify event type, subtype, and scope.
- `PSERIES_IOEI_RPC_MAX_LEN` bounds the embedded RPC payload size.
- `struct pseries_io_event` models the version-6 platform event log I/O-event data payload.
- `pseries_ioei_notifier_list` is the exported atomic notifier chain head.

## Control Flow
- Firmware or platform code decodes an I/O event into `struct pseries_io_event`.
- Registered listeners on `pseries_ioei_notifier_list` are notified so they can react to rebalance, node online/offline, dump-size change, or service-processor-originated events.

## Dependencies
- Depends on Linux notifier infrastructure and on pSeries event-delivery code elsewhere.

## Integration Points
- Used by pSeries error recovery, dynamic reconfiguration, and topology-management code reacting to firmware-originated I/O events.

## Risks
- Scope/subtype combinations must be interpreted correctly by listeners.
- RPC payload handling is bounded but still variable-length, so consumers must not overread.

## Test/Build Signals
- Compile-time coverage is limited to pSeries I/O-event support.
- Runtime validation requires injected or firmware-generated platform I/O events and notifier delivery checks.
