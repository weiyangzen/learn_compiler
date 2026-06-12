# Research: sources/linux/drivers/bus/mhi/common.h

## Purpose
Defines shared MHI register offsets, bitfields, ring-element encodings, context layouts, packet/event enums, and a state-to-string helper used by both host and endpoint MHI implementations.

## Important APIs/data structures
- Register offset macros for MHI core, BHI, and BHIE blocks.
- Bitfield macros such as `MHICTRL_MHISTATE_MASK`, `BHI_STATUS_MASK`, `BHIE_TXVECSTATUS_STATUS_BMSK`.
- TRE/event construction and decode macros:
  - command TRE helpers
  - transfer TRE helpers
  - event TRE helpers for state change, EE, and command completion
- Enums:
  - `enum mhi_pkt_type`
  - `enum mhi_ev_ccs`
  - `enum mhi_ch_state`
  - `enum mhi_cmd_type`
- Shared context and ring structures:
  - `struct mhi_event_ctxt`
  - `struct mhi_chan_ctxt`
  - `struct mhi_cmd_ctxt`
  - `struct mhi_ring_element`
- `mhi_state_str()` inline helper for logging.

## Control flow
- This header does not execute runtime logic, but it defines the binary contract that drives:
  - host firmware download register programming
  - endpoint MMIO emulation and ring parsing
  - state transition decoding and debug output
- TRE macros directly shape event and command elements queued by the endpoint and interpreted by both sides.

## Dependencies
- Public `<linux/mhi.h>` type definitions.
- Bitfield and endianness helpers.

## Integration points
- Included by MHI endpoint internals and host code, making it the common protocol vocabulary for this subset.
- Debugfs and logging use `mhi_state_str()` and the context-mask macros.

## Risks
- This is effectively a protocol header; incorrect offsets or field masks would corrupt host/device communication.
- Macros encode protocol assumptions into call sites, so subtle mistakes propagate widely and are hard to localize.
- Shared use by host and endpoint means incompatible edits can break both halves simultaneously.

## Test/build signals
- Compilation of both `mhi/ep` and `mhi/host` depends on these declarations.
- Runtime validation is indirect: correct ring parsing, firmware download, state changes, and debug output all rely on these constants.
