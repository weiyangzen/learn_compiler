# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_async_events.h

## Purpose
This auto-generated header enumerates Gaudi asynchronous event IDs. It provides the canonical numeric namespace for hardware, firmware, and driver components that exchange interrupt or fault/event identifiers across the platform.

## Important APIs/data structures
Primary data structure:
- `enum gaudi_async_event_id`: a dense but not perfectly gap-free ID space covering hardware errors, queue-manager notifications, firmware lifecycle events, reset requests, NIC status, thermal/power events, and various engine-specific reports.

Important event classes visible from names:
- PCIe, TPC, MME, DMA, SRAM, NIC, DMA interface, HBM, MMU, PLL, PSOC, and GIC fault events.
- Decoder/ECC and response events such as `*_DEC`, `AXI_ECC`, `L2_RAM_ECC`, `*_RSP`.
- Performance/debug or engine-local notifications like `TPC*_BMON_SPMU`, `TPC*_KRN_ERR`.
- Queue-manager and core events near the tail: `TPC*_QM`, `DMA*_QM`, `NIC*_QM*`, `DMA*_CORE`, `NIC*_QP*`.
- Firmware and control-plane events: `PI_UPDATE`, `HALT_MACHINE`, `INTS_REGISTER`, `SOFT_RESET`, `FW_ALIVE_S`, `DEV_RESET_REQ`, `PKT_QUEUE_OUT_SYNC`.

`GAUDI_EVENT_SIZE` terminates the enum and provides a count boundary for tables indexed by event ID.

## Control flow
The file itself has no logic, but it defines the event vocabulary that drives asynchronous control flow elsewhere:
1. Hardware or firmware raises an event using one of these IDs.
2. Interrupt/event dispatch code maps the numeric ID to handling logic.
3. Consumers branch by event class: fatal error handling, ECC reporting, queue-service signaling, reset orchestration, or firmware liveness processing.

The enum ordering also matters because other tables can index directly by numeric event ID.

## Dependencies
Direct dependencies:
- None beyond enum support.

Implicit dependencies:
- Event routing tables and IRQ handlers.
- Firmware components that emit IDs expected by the host.
- Companion mapping headers that attach names or CPU-facing IDs to these event numbers.

## Integration points
- Interrupt dispatch and event-demultiplexing code.
- Error logging and telemetry paths.
- Queue-manager service paths through the `*_QM` events.
- Firmware/host coordination for liveness and reset control.

This header is especially tightly coupled to any array indexed by event ID, including mapping tables and statistics structures.

## Risks
- Event IDs are protocol values. Renumbering or manual edits would break firmware/driver compatibility.
- Gaps and clustered ranges mean callers must not assume every integer in the range is a valid event.
- Similar names across engine instances increase the risk of copy/paste handling mistakes.

## Test/build signals
- Compile-time use is straightforward and safe.
- Validation depends on cross-checking with mapping tables and observing actual interrupt handling under hardware or simulator tests.
- `GAUDI_EVENT_SIZE` is a useful boundary signal for array sizing, but no static assertions are present here.

