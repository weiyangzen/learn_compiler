# Research: sources/linux/drivers/bus/mhi/ep/internal.h

## Purpose
Defines the private endpoint-side MMIO layout, ring bookkeeping types, and cross-file function declarations used by the MHI endpoint stack.

## Important APIs/data structures
- Endpoint register-offset macros such as `EP_MHICTRL`, `EP_MHISTATUS`, `EP_BHI_EXECENV`, and doorbell offsets.
- Interrupt-mask/status/clear macros for control, command-doorbell, channel-doorbell, and event-doorbell handling.
- `union mhi_ep_ring_ctx`: overlay for command, event, channel, and generic ring contexts.
- `struct mhi_ep_ring`: endpoint-side ring state including cached descriptors, offsets, doorbell register offsets, interrupt vector/moderation data, and start state.
- `struct mhi_ep_chan`: channel state including name, associated device, transfer callback, channel state, transfer offsets, and partial-TRE bookkeeping.
- `struct mhi_ep_cmd`, `struct mhi_ep_event`, `struct mhi_ep_state_transition`, `struct mhi_ep_ring_item`.
- Function declarations spanning ring management, MMIO helpers, and endpoint core/state-machine helpers.

## Control flow
- As a header, it supplies the internal ABI that lets `main.c`, `mmio.c`, `ring.c`, and `sm.c` cooperate.
- The ring and MMIO helper prototypes define the layering:
  - `mmio.c` owns endpoint register access and interrupt enable/mask logic
  - `ring.c` owns ring caching and producer/consumer movement
  - `sm.c` owns state transition validation
  - `main.c` orchestrates controller/device behavior using all of the above

## Dependencies
- Includes the shared protocol definitions from `../common.h`.
- Depends on public endpoint types from `<linux/mhi_ep.h>` in the C files that include it.

## Integration points
- Central private contract for the entire MHI endpoint subsystem in this subset.
- Field meanings line up with callback hooks supplied by controller drivers through `struct mhi_ep_cntrl`.

## Risks
- The endpoint implementation assumes exact structure semantics here; field or macro drift can break multiple C files at once.
- Doorbell and interrupt-mask macros encode endpoint-specific register layout assumptions that must match hardware.

## Test/build signals
- All endpoint source files compile against this header, so signature drift tends to surface at build time.
- Runtime validation is indirect through correct ring startup, doorbell handling, and state transitions.
