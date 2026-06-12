# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_events.h

## Purpose
This auto-generated header defines `enum gaudi2_async_event_id`, the canonical numeric ID space for Gaudi2 asynchronous events. It provides a flat event catalog spanning PCIe errors, ECC reports, PLL and crossbar faults, queue-manager events, CPU notifications, NIC status, ARC power states, and many per-engine conditions.

## Important APIs/data structures
The key data structure is:
- `enum gaudi2_async_event_id`

The enumeration begins at explicit value `32` and ends with `GAUDI2_EVENT_SIZE`. Visible event families include:
- PCIe core/interface/PHY single and double errors.
- Per-TPC, MME, DMA, SRAM, HBM MC, and HMMU ECC SERR/DERR events.
- CPU, PSOC, GIC, CPLD, packet, reset, and firmware-environment events.
- PLL, XBAR, decoder, ARC, and AXI-related fault events.
- Queue-manager events for TPC, MME, HDMA, PDMA, NIC, and rotators, including `GAUDI2_EVENT_ROTATOR0_ROT0_QM`.
- Per-NIC engine status events and ARC power/readiness events.

The breadth of the enum matches architectural counts in `gaudi2.h`, such as TPC, MME, PDMA, NIC macro, and XBAR counts.

## Control flow
There is no runtime code here, but the enum enables a common event-handling flow:
1. Hardware or firmware emits an async event ID.
2. Driver or firmware-side dispatch code matches the numeric ID against this enum.
3. Recovery, logging, interrupt routing, or telemetry code handles the event according to its family.

The explicit numbering indicates ABI-style stability matters; consumers likely exchange these IDs across firmware/driver boundaries.

## Dependencies
- Depends conceptually on Gaudi2 engine topology constants from `gaudi2.h`, which explain the repeated event families.
- Depends on event-dispatch or interrupt code elsewhere in the driver/firmware stack; this file only provides identifiers.
- Uses the common auto-generated style and “do not edit” contract.

## Integration points
- Interrupt/event-routing code can switch on `gaudi2_async_event_id` values.
- Health monitoring and RAS code can map ECC and interconnect errors to counters, logs, and recovery actions.
- Scheduler or engine-specific recovery code can react to per-engine `*_QM` events, including the rotator queue-manager event in this work item’s scope.
- Firmware-host protocols can use the enum as a shared contract for asynchronous notifications.

## Risks
- The enum is very large and sparse by subsystem, so hand-maintained switch statements can easily miss new event IDs.
- Numeric stability matters; reordering or reusing values would likely break interoperability with firmware or telemetry consumers.
- Event names are descriptive but still high-level; many events require subsystem-specific context to interpret correctly.

## Test/build signals
- Build signal: the enum provides compile-time symbols and a final `GAUDI2_EVENT_SIZE` sentinel for bounds checks or table sizing.
- Runtime signal: correct integration would be observed through consistent decoding of async notifications and accurate subsystem-specific recovery paths.
