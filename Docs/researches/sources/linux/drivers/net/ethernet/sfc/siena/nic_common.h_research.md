# Research: sources/linux/drivers/net/ethernet/sfc/siena/nic_common.h

## Purpose
`nic_common.h` contains shared inline helpers and declarations for NIC revisions, descriptor/event ring access, queue dispatch, event processing, interrupts, DMA buffers, register dumps, and statistics. It is a lightweight companion to `net_driver.h` for common NIC mechanics.

## Important APIs/Data Structures
- Revision constants define Siena A0, Huntington A0, and EF100 revision numbers for capability and ethtool register-dump logic.
- `efx_event()`, `efx_event_present()`, `efx_tx_desc()`, and `efx_rx_desc()` provide ring-addressing helpers.
- TX helpers dispatch to `efx->type` hooks and decide whether a single descriptor may be pushed.
- RX helpers dispatch RX probe/init/remove/write/defer-refill operations to NIC type hooks.
- Event helpers dispatch event queue probe/init/fini/remove/process/read-ack operations.
- `efx_update_diff_stat()` ensures computed difference stats never decrease.
- Declarations expose interrupt init/fini/test, buffer allocation, register dump, stats description/update, and RX no-desc stat correction.

## Control Flow
Most functions are inline dispatchers: common code calls a stable helper, which calls the appropriate function pointer in `struct efx_nic_type`. Ring helpers compute descriptor/event pointers by masking indices into DMA ring memory. `efx_event_present()` checks both 32-bit halves of an event against all-ones sentinel values so it is robust against non-atomic DMA writes.

## Dependencies
- Includes `net_driver.h`, `efx_common.h`, `mcdi.h`, and `ptp.h`.
- Relies on `struct efx_nic_type` hooks defined in `net_driver.h`.
- Uses local bitfield types and event/descriptor storage types through included headers.

## Integration Points
- Used by queue management, event processing, interrupt handling, RX refill, and stats code.
- `rx_common.c` uses RX queue dispatch and recycle-ring sizing.
- `nic.c` implements many declarations from this header.
- PTP is included so common code can attach timestamps where channel sync events are valid.

## Risks
- `efx_event_present()` relies on the event clear convention of writing all ones; hardware/event format changes must preserve this invariant.
- `efx_nic_may_push_tx_desc()` contains hardware workaround-sensitive logic for push descriptors.
- Inline dispatchers assume `efx->type` callbacks are populated for the active hardware.
- Ring pointer helpers assume buffer memory has been allocated and indices are within masked ring bounds.

## Test/Build Signals
- Build success validates inlines against the vtable layout.
- Event self-tests, TX queue push behavior, RX descriptor refill, event queue processing, register dump, and stats paths exercise these helpers.
