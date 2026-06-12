# Research: sources/linux/drivers/bus/mhi/ep/mmio.c

## Purpose
Provides endpoint-side MMIO helpers for reading and writing the emulated MHI register space, handling interrupt mask/status registers, and extracting host-programmed context and doorbell base addresses.

## Important APIs/data structures
- Basic accessors:
  - `mhi_ep_mmio_read()`
  - `mhi_ep_mmio_write()`
  - `mhi_ep_mmio_masked_read()`
  - `mhi_ep_mmio_masked_write()`
- State/interrupt helpers:
  - `mhi_ep_mmio_get_mhi_state()`
  - `mhi_ep_mmio_enable_ctrl_interrupt()`
  - `mhi_ep_mmio_enable_cmdb_interrupt()`
  - `mhi_ep_mmio_enable_chdb_interrupts()`
  - `mhi_ep_mmio_mask_interrupts()`
- Context/doorbell helpers:
  - `mhi_ep_mmio_get_chc_base()`
  - `mhi_ep_mmio_get_erc_base()`
  - `mhi_ep_mmio_get_crc_base()`
  - `mhi_ep_mmio_get_db()`
- Reset/init helpers:
  - `mhi_ep_mmio_set_env()`
  - `mhi_ep_mmio_clear_reset()`
  - `mhi_ep_mmio_reset()`
  - `mhi_ep_mmio_init()`
  - `mhi_ep_mmio_update_ner()`

## Control flow
- Accessor helpers wrap direct `readl()` / `writel()` to the controller MMIO window.
- Interrupt enable/disable helpers manipulate the endpoint interrupt-mask registers, including local cached channel-doorbell mask state.
- `mhi_ep_mmio_read_chdb_status_interrupts()` snapshots all channel interrupt-status rows into controller state and returns whether any bits were set.
- Base-address getters reconstruct 64-bit host context pointers from high/low MMIO registers.
- `mhi_ep_mmio_get_db()` reconstructs a ring doorbell pointer from the ring's configured high/low offsets.
- `mhi_ep_mmio_reset()` clears MHI control/status registers and all interrupt pending bits.
- `mhi_ep_mmio_init()` reads capability registers such as doorbell offsets and number of event/hardware-event rings, initializing endpoint-side cached values.

## Dependencies
- Endpoint internal register macros from `internal.h`.
- Generic bitfield helpers and MMIO accessors.
- `struct mhi_ep_cntrl` fields populated/consumed by `main.c`.

## Integration points
- Called heavily by `main.c` during power-up, IRQ handling, reset, and host-context caching.
- `ring.c` uses `mhi_ep_mmio_get_db()` to track ring producer movement.
- `sm.c` relies on MMIO state writes to expose endpoint state transitions to the host.

## Risks
- Interrupt-mask semantics are inverted from the usual convention for some registers; callers must use these wrappers instead of assuming generic mask behavior.
- Cached channel-doorbell mask state must stay synchronized with actual MMIO writes or interrupt filtering will be wrong.
- Incorrect high/low register reconstruction would corrupt host-context mappings and ring-doorbell tracking.

## Test/build signals
- Build coverage is through its inclusion in the composite endpoint object.
- Runtime validation appears as successful host state detection, interrupt delivery, and proper context-base extraction during endpoint bring-up.
