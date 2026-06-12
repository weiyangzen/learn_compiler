# Research: sources/linux/drivers/infiniband/hw/hfi1/opfn.h

## Purpose
`opfn.h` defines the HFI1 Omni-Path Feature Negotiation interface and documents the protocol. It declares the per-QP OPFN state, capability codes, packet markers, reserved atomic address, work request opcode alias, and public functions implemented in `opfn.c`.

## Important APIs and Data Structures
- `IB_BTHE_E_SHIFT` identifies the BTH bit used to indicate OPFN support.
- `HFI1_VERBS_E_ATOMIC_VADDR` is the special virtual address used to recognize OPFN compare-swap requests.
- `enum hfi1_opfn_codes` currently defines no feature, TID RDMA, and max sentinel.
- `struct hfi1_opfn_data` tracks whether the peer supports extended verbs, requested/completed capability bitmasks, current in-progress capability, serialization lock, and deferred work item.
- `IB_WR_OPFN` aliases `IB_WR_RESERVED3` for OPFN work requests.
- Public functions cover workqueue request sending, response/reply/error handling, QP initialization, connection-request triggering, and global init/exit.

## Control Flow
- The header documentation describes the protocol: one RC QP observes an extended BTH bit, posts an OPFN atomic request carrying local parameters, the peer returns its parameters in the atomic response, and both sides then select compatible feature parameters.
- Runtime state transitions are implemented by `opfn.c`; this header defines the state fields those transitions mutate.

## Dependencies
- Includes Linux workqueue support, RDMA verbs, and RDMAVT QP headers.
- Depends on RDMA core preserving the reserved opcode and on HFI1 code interpreting the special atomic virtual address.

## Integration Points
- QP private data embeds `struct hfi1_opfn_data`.
- RC send/receive and QP state-management paths include this header to call OPFN hooks.
- TID RDMA negotiation uses the TID RDMA capability code defined here.

## Risks
- The protocol depends on using a reserved BTH bit and reserved work request opcode; any upstream semantic change to those reserved fields would need coordinated updates.
- `requested` and `completed` are bitmasks indexed by capability code, so new codes must remain compatible with the bit operations in `opfn.c`.
- The documentation says ULPs have no OPFN awareness; leaking OPFN-specific behavior into user-visible semantics would violate that layering.

## Test and Build Signals
- Build signals include all callers agreeing on `struct hfi1_opfn_data` layout and function prototypes.
- Runtime validation is visible through `opfn.c` tracepoints and successful TID RDMA capability negotiation on RC QPs.
