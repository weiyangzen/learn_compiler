# Research: sources/linux/drivers/infiniband/core/opa_smi.h

## Purpose
`opa_smi.h` declares the OPA-specific Subnet Management Interface helpers used by the MAD core. It bridges OPA SMP routing logic into the generic MAD/SMI flow and provides inline checks for when OPA directed-route SMPs should be handled locally.

## Important APIs/Data Structures
- Declared external helpers are `opa_smi_handle_dr_smp_recv()`, `opa_smi_get_fwd_port()`, `opa_smi_check_forward_dr_smp()`, and `opa_smi_handle_dr_smp_send()`.
- Inline helpers are `opa_smi_check_local_smp()` and `opa_smi_check_local_returning_smp()`.
- The functions operate on `struct opa_smp`, `enum smi_action`, and `enum smi_forward_action`.
- Local handling depends on `struct ib_device::ops.process_mad`, OPA SMP direction, hop pointer, and hop count.

## Control Flow
- Incoming OPA directed-route SMPs are first adjusted by `opa_smi_handle_dr_smp_recv()` and classified by `opa_smi_check_forward_dr_smp()`.
- If forwarding is needed, `opa_smi_get_fwd_port()` supplies the output port to the MAD core response/forwarding path.
- Outgoing OPA directed-route SMPs are adjusted by `opa_smi_handle_dr_smp_send()`.
- `opa_smi_check_local_smp()` returns `IB_SMI_HANDLE` for outbound/non-returning local handling when `process_mad` exists, the packet is not returning, and `hop_ptr == hop_cnt + 1`.
- `opa_smi_check_local_returning_smp()` returns `IB_SMI_HANDLE` for returning SMPs when `process_mad` exists and `hop_ptr == 0`.

## Dependencies
- Includes public IB and OPA SMI headers plus the local generic `smi.h`.
- Used by `mad.c` in OPA-capable MAD receive and outgoing directed-route handling paths.
- Assumes OPA SMP direction is obtained with `opa_get_smp_direction()`.

## Integration Points
- The MAD core selects OPA SMI handling when the port supports OPA MADs and the MAD header uses OPA management base/class versions.
- Low-level device drivers receive locally handled OPA SMPs through `device->ops.process_mad`.
- Switch forwarding paths depend on the forward-port helper to route directed SMPs correctly.

## Risks
- Hop pointer/count conditions implement spec-defined local delivery; off-by-one changes would misroute OPA SMPs.
- The inline helpers deliberately discard packets when no `process_mad` callback exists; changing that would alter local SMA/SM delivery semantics.
- OPA and IB SMP formats differ, so callers must only use these helpers after confirming OPA base/class version compatibility.

## Test/Build Signals
- Build coverage requires OPA MAD definitions and the generic MAD core.
- Runtime tests should cover outbound directed-route OPA SMPs, returning SMPs with `hop_ptr == 0`, forwarding on switch-capable devices, and discard behavior when `process_mad` is absent.
