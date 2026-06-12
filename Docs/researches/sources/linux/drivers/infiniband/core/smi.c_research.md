# Research: sources/linux/drivers/infiniband/core/smi.c

## Purpose

`smi.c` implements directed-route Subnet Management Packet handling for InfiniBand and OPA. It validates hop pointers/counts, updates hop state on send/receive, determines whether packets are local, forwarded, or discarded, and extracts forwarding ports.

## Important APIs/Data Structures

- `smi_handle_dr_smp_send()` and `opa_smi_handle_dr_smp_send()` adjust outgoing directed-route SMP state.
- `smi_handle_dr_smp_recv()` and `opa_smi_handle_dr_smp_recv()` validate and adjust received directed-route SMP state.
- `smi_check_forward_dr_smp()` and `opa_smi_check_forward_dr_smp()` classify forwarding action.
- `smi_get_fwd_port()` and `opa_smi_get_fwd_port()` return the next hop port from initial or return path arrays.
- Internal helpers operate on generic hop pointer/count/path fields, direction, switch flag, and permissive LID flags.

## Control Flow

Send handling first rejects excessive hop counts. For outbound SMPs it increments `hop_ptr` through first, intermediate, and final-hop cases and requires expected initial-path port matches. For returning SMPs it decrements `hop_ptr` through reverse cases and checks the return path. Receive handling mirrors this but also records the return path on outbound receive and validates next-hop port bounds against physical port count.

Forward classification is side-effect free: intermediate hops return `IB_SMI_FORWARD`, end-of-directed-route permissive cases return `IB_SMI_SEND` or local depending on direction and permissive LID state, and all other states default to local.

## Dependencies

- Public SMP structures and direction helpers from `<rdma/ib_smi.h>`.
- Local declarations from `smi.h` and OPA declarations from `opa_smi.h`.
- IB and OPA permissive LID constants and path array layout conventions.

## Integration Points

MAD/SMA processing uses these helpers to decide whether a management packet should be handled locally, sent onward, forwarded by a switch, or discarded. The OPA wrappers allow the same core logic to operate on OPA SMP layouts.

## Risks

- Directed-route behavior is specified by detailed IB C14 cases; small off-by-one mistakes in `hop_ptr` logic can misroute or drop management traffic.
- Non-switch ports must discard intermediate-hop traffic; incorrect `is_switch` values change security and routing behavior.
- `smi_get_fwd_port()` assumes callers only ask when the current hop state makes the array index valid.
- OPA and IB wrappers must map direction and permissive LID fields correctly into the shared helper.

## Test/Build Signals

- Build signals include both IB and OPA SMI callers resolving the helper symbols.
- Tests should cover outbound and returning paths for hop counts 0, intermediate hops, final hops, invalid hop counts, permissive and non-permissive LIDs, and switch versus non-switch behavior.
- Runtime signals include correct subnet manager discovery and directed-route MAD forwarding across switches.
