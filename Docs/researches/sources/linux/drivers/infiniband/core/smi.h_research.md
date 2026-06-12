# Research: sources/linux/drivers/infiniband/core/smi.h

## Purpose

`smi.h` declares core Subnet Management Interface actions and helper APIs for directed-route SMP processing. It also provides inline checks for when local SMA/SM processing should handle an SMP.

## Important APIs/Data Structures

- `enum smi_action` has `IB_SMI_DISCARD` and `IB_SMI_HANDLE`.
- `enum smi_forward_action` has `IB_SMI_LOCAL`, `IB_SMI_SEND`, and `IB_SMI_FORWARD`.
- Declared helpers include `smi_handle_dr_smp_recv()`, `smi_handle_dr_smp_send()`, `smi_check_forward_dr_smp()`, and `smi_get_fwd_port()`.
- Inline helpers `smi_check_local_smp()` and `smi_check_local_returning_smp()` test process-mad availability, SMP direction, and hop pointer terminal conditions.

## Control Flow

The inline local checks are simple predicates. Non-returning SMPs are local when `process_mad` exists, direction is outbound, and `hop_ptr == hop_cnt + 1`. Returning SMPs are local when `process_mad` exists, direction is returning, and `hop_ptr == 0`. Otherwise the packet is discarded at this local-check stage.

## Dependencies

- `<rdma/ib_smi.h>` supplies `struct ib_smp` and `ib_get_smp_direction()`.
- `struct ib_device` is expected from including contexts and must provide `ops.process_mad`.

## Integration Points

MAD receive/send paths include this header to classify SMPs before local processing or forwarding. The declarations are implemented in `smi.c`, while the inline helpers keep common terminal-hop checks close to callers.

## Risks

- Local handling depends on `device->ops.process_mad`; devices without that operation discard otherwise terminal SMPs.
- The inline predicates encode specific IB spec cases, so callers must use the right helper for outbound versus returning SMPs.
- The header exposes only IB variants; OPA-specific helpers are declared separately in `opa_smi.h`.

## Test/Build Signals

- Build signals include SMI callers compiling against the enums and prototypes.
- Behavioral tests should verify terminal hop states are handed to local SMA/SM only when `process_mad` exists.
- Directed-route packet tests should pair these inline checks with the full send/receive handling in `smi.c`.
