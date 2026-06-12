# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_mad.c

## Purpose
This file handles management datagrams for mthca devices, forwarding supported MADs to firmware through `MAD_IFC`, maintaining subnet-manager AH state, snooping SM changes to synthesize RDMA events, and registering MAD send agents.

## Important APIs/Data Structures
- `mthca_process_mad()` is the provider MAD callback.
- `mthca_create_agents()` and `mthca_free_agents()` manage per-port SMI/GSI MAD agents.
- `mthca_update_rate()` caches active port rate from `ib_query_port()`.
- `update_sm_ah()` maintains an AH to the subnet manager for trap forwarding.
- `smp_snoop()` emits LID, P_Key, and client-reregister events from observed SMP SETs.
- `node_desc_override()` replaces firmware node-description responses with the kernel `ib_device` node description.

## Control Flow
Incoming MADs are filtered by management class and method. Locally generated traps with permissive source LID are forwarded to the cached SM AH and consumed. Supported SMP/PMA/vendor GET/SET requests are passed to `mthca_MAD_IFC()`. Successful SMP SETs are snooped for local event generation, node description GET responses are overridden, directed-route responses get the return bit, and trap represses are consumed without a reply.

## Dependencies
- Includes RDMA verbs, MAD, and SMI headers.
- Uses `mthca_cmd.h` for `mthca_MAD_IFC()`.
- Depends on AH creation/destruction through RDMA core and mthca provider operations.
- Uses RDMA event dispatch and MAD agent registration APIs.

## Integration Points
- Registered as part of device provider functionality after HCA setup.
- Uses mthca AH code for SM AH creation and QP/MAD agent state stored in `struct mthca_dev`.
- Firmware handles actual MAD execution through the command layer.

## Risks
- Trap forwarding relies on cached `sm_ah`; traps are dropped if no AH is available.
- MAD filtering must avoid sending unsupported SMInfo/vendor SMPs to firmware.
- Locking around `sm_ah` protects replacement and trap posting, but destroy/register ordering remains important at teardown.

## Test/Build Signals
- Build signal is linkage with RDMA MAD core and command wrappers.
- Runtime signals include successful `ib_register_mad_agent()` for SMI/GSI on each port, correct subnet events on SMP SETs, trap forwarding to SM, and successful PMA/vendor MAD responses.
