# Research: sources/linux/drivers/infiniband/core/agent.c

## Purpose

`agent.c` implements the small RDMA MAD agent layer used by the InfiniBand core to send management responses on SMI and GSI queue pairs. It opens per-port send-only MAD agents, tracks them in a global list, and provides `agent_send_response()` for replying to received management datagrams with the right address handle, queue pair, P_Key index, and MAD size.

## Important APIs and Data Structures

- `struct ib_agent_port_private` stores one list node plus `agent[2]`, where index `0` is the SMI agent and index `1` is the GSI agent.
- `ib_agent_port_open()` allocates the per-port object and conditionally registers SMI/GSI send-only MAD agents based on `rdma_cap_ib_smi()` and `rdma_cap_ib_cm()`.
- `ib_agent_port_close()` removes the per-port object from the global list, unregisters the MAD agents, and frees the object.
- `agent_send_response()` creates an AH from a receive WC/GRH, allocates a send MAD, copies the response MAD bytes, and posts the send.
- `agent_send_handler()` is the MAD send completion callback; it destroys the AH and frees the send buffer.
- `ib_agent_port_list` and `ib_agent_port_list_lock` are the global lookup registry for opened agent ports.

## Control Flow

Open flow:

1. `ib_agent_port_open()` allocates `ib_agent_port_private`.
2. If the port supports SMI, it registers an `IB_QPT_SMI` MAD agent.
3. If the port supports CM/GSI, it registers an `IB_QPT_GSI` MAD agent.
4. On success, it appends the object to `ib_agent_port_list`; on partial failure, it unregisters any registered agent and frees memory.

Response flow:

1. `agent_send_response()` chooses the lookup port: switches use port `0`, other devices use the incoming `port_num`.
2. It looks up the private port object under the global spinlock.
3. It selects `agent[qpn]`, creates an AH from the incoming WC/GRH, and adjusts OPA response length when an OPA port receives a non-OPA base version.
4. It allocates a send MAD, copies the caller-provided MAD payload, attaches the AH, and posts the send.
5. For IB switches, it writes the outgoing port into the private send WR before posting.
6. Completion reaches `agent_send_handler()`, which releases the AH and MAD buffer.

Close flow removes the object from the list while locked, then unregisters GSI and SMI agents outside the list lock.

## Dependencies

- Linux core facilities: `list_head`, spinlocks, slab allocation, `memcpy()`.
- RDMA MAD APIs: `ib_register_mad_agent()`, `ib_unregister_mad_agent()`, `ib_create_send_mad()`, `ib_post_send_mad()`, `ib_free_send_mad()`.
- AH helpers: `ib_create_ah_from_wc()` and `rdma_destroy_ah()`.
- RDMA capability helpers: `rdma_cap_ib_switch()`, `rdma_cap_ib_smi()`, and `rdma_cap_ib_cm()`.
- Local headers: `agent.h`, `smi.h`, and `mad_priv.h`.

## Integration Points

- Exported through `agent.h` to the RDMA core components that need generic management response sending.
- Relies on the MAD subsystem for QP-specific agent registration and send completion.
- Switch handling integrates with lower MAD internals by using `struct ib_mad_send_wr_private` to override `send_wr.port_num`.
- OPA and IB management MAD sizing integrate with constants such as `OPA_MGMT_BASE_VERSION`, `IB_MGMT_MAD_SIZE`, and `IB_MGMT_MAD_HDR`.

## Risks

- `agent_send_response()` indexes `agent[qpn]` without local range checking; callers must pass only the expected SMI/GSI indices.
- Lookup and list membership are protected, but the returned `port_priv` is used after unlocking. Correctness depends on open/close lifecycle serialization elsewhere in the RDMA core.
- If AH creation or send MAD allocation fails, the function logs and exits; callers do not receive a status.
- OPA length fallback truncates/normalizes to `IB_MGMT_MAD_SIZE` for non-OPA base version, so incorrect base version handling could produce malformed management replies.

## Test and Build Signals

- Compile coverage should catch signature drift against RDMA MAD APIs and the private send WR layout.
- Runtime error logs include "Unable to find port agent", AH creation failures, send MAD allocation failures, and post failures.
- Functional signals are successful MAD responses on SMI/GSI paths, including switch forwarding and OPA/non-OPA MAD length behavior.
- Lifecycle testing should cover ports with only SMI, only GSI, both agents, and error unwinding from failed second-agent registration.
