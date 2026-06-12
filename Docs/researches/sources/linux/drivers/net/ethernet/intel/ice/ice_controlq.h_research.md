# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_controlq.h

## Purpose

`ice_controlq.h` defines the shared data structures, queue types, ring helper macros, buffer size limits, firmware API expectation macros, and timeout constants used by ICE control queue implementation and callers. It is the contract between control queue implementation and higher firmware-command code.

## Important APIs and Data Structures

- `enum ice_ctl_q` names software-visible queue types: unknown, AdminQ, mailbox, and sideband.
- `struct ice_ctl_q_ring` stores descriptor DMA memory, per-descriptor DMA buffer info, ring indices, descriptor count, and hardware register addresses/masks.
- `struct ice_ctl_q_info` groups SQ/RQ rings, configured depths and buffer sizes, last send status, queue type, and per-ring mutexes.
- `struct ice_sq_cd` optionally receives a writeback descriptor for send commands.
- `struct ice_rq_event_info` carries a received descriptor plus caller-provided event buffer metadata.
- `ICE_CTL_Q_DESC(R, i)` indexes a descriptor in a ring's coherent descriptor area.
- `ICE_CTL_Q_DESC_UNUSED(R)` computes free SQ descriptors using `next_to_clean`, `next_to_use`, and ring count.

## Control Flow

This header does not implement runtime control flow. It shapes the flow in `ice_controlq.c`: queue setup fills register fields in `struct ice_ctl_q_ring`, allocation sets descriptor and buffer pointers, send paths use `ICE_CTL_Q_DESC()` and `ICE_CTL_Q_DESC_UNUSED()`, and receive paths store event results in `struct ice_rq_event_info`.

Firmware API version macros are selected by MAC type through `EXP_FW_API_VER_MAJOR_BY_MAC()` and `EXP_FW_API_VER_MINOR_BY_MAC()`, which are consumed by the AdminQ version check during initialization.

## Dependencies

- Includes `ice_adminq_cmd.h` for `struct libie_aq_desc` and Admin Queue command constants.
- Uses `struct ice_dma_mem`, `struct mutex`, `enum libie_aq_err`, and `ICE_MAC_E830` from the broader ICE type/include graph.
- The register fields are plain numeric addresses/masks populated by implementation code from generated hardware register macros.

## Integration Points

- `ice_common.h` and firmware command modules rely on these types to store queues inside `struct ice_hw`.
- `ice_controlq.c` is the direct implementation consumer.
- All AQ wrappers that pass `struct ice_sq_cd` or receive `struct ice_rq_event_info` use the structures defined here.

## Risks

- `ICE_CTL_Q_DESC_UNUSED()` assumes normal ring invariants and reserves one descriptor; misuse on uninitialized or corrupted rings can produce misleading free counts.
- The descriptor macro casts the ring virtual address to `struct libie_aq_desc *`; descriptor memory must be allocated and aligned as expected.
- API version macros encode driver/firmware compatibility policy; stale expected values can cause spurious warnings or load refusal.
- Buffer length constants must match firmware limits for AdminQ, mailbox, and sideband queues.

## Test and Build Signals

- Compile-time signal is broad: any mismatch in descriptor, mutex, or DMA memory declarations breaks files that include this header.
- Runtime validation comes indirectly through AdminQ initialization, firmware version negotiation, and successful command/event exchange.
- Ring-index correctness is observable through queue full, timeout, or receive-event pending behavior in `ice_controlq.c`.
