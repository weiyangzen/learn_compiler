# Research: sources/linux/drivers/infiniband/core/agent.h

## Purpose

`agent.h` declares the internal RDMA core management-agent interface implemented by `agent.c`. It exposes per-port agent lifecycle operations and a helper for sending MAD responses without revealing the private list and MAD-agent bookkeeping.

## Important APIs and Data Structures

- `ib_agent_port_open(struct ib_device *device, int port_num)` opens the internal SMI/GSI send agents for a device port.
- `ib_agent_port_close(struct ib_device *device, int port_num)` tears down those agents.
- `agent_send_response(...)` sends a response MAD based on the original MAD header, GRH, work completion, device, port, QP index, response length, and OPA mode.
- No private structures are exposed; the header intentionally keeps `struct ib_agent_port_private` hidden in `agent.c`.

## Control Flow

The header participates in the broader flow by allowing other RDMA core code to:

1. Open internal management agents when a port becomes available.
2. Use `agent_send_response()` when a management request needs a MAD reply.
3. Close the agents during port/device teardown.

The actual locking, allocation, registration, and send completion behavior is delegated to `agent.c`.

## Dependencies

- Includes `<linux/err.h>` for error pointer conventions used by RDMA core code.
- Includes `<rdma/ib_mad.h>` for `struct ib_mad_hdr`, `struct ib_grh`, `struct ib_wc`, `struct ib_device`, and MAD-related declarations.
- Depends on the RDMA core device and MAD type definitions being available to all includers.

## Integration Points

- Used by RDMA core files that need internal MAD response support.
- Connects MAD receive-side code to the send-only SMI/GSI agents registered in `agent.c`.
- Encapsulates OPA-specific response sizing through the `opa` parameter on `agent_send_response()`.

## Risks

- The `qpn` parameter is an integer rather than an enum or bounded type, so misuse can become an out-of-bounds array access in the implementation.
- The header does not document ownership or lifetime expectations for `mad_hdr`, `grh`, and `wc`; callers must follow the implementation's copy-before-return behavior and AH construction requirements.
- These functions are internal-style declarations, so ABI stability is not implied even though the names are globally visible in the kernel build.

## Test and Build Signals

- Build failures will surface if RDMA MAD type signatures change.
- Static analysis can check for mismatched `agent_send_response()` argument ordering because the function has many adjacent scalar arguments.
- Functional validation comes from management response paths that include SMI, GSI, switch ports, and OPA-capable devices.
