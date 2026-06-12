# Research: sources/linux/drivers/infiniband/hw/hfi1/opa_compat.h

## Purpose
`opa_compat.h` collects OPA-specific constants and small helpers required by HFI1 before or outside equivalent RDMA core definitions. It bridges HFI1 management code to OPA SMA/PMA attribute IDs, status values, and port physical-state semantics.

## Important APIs and Data Structures
- OPA SMA attribute IDs cover congestion info, HFI congestion log/settings, and congestion control table.
- OPA PMA attribute IDs cover port status, clear port status, data counters, error counters, and error info.
- `OPA_PM_STATUS_REQUEST_TOO_LARGE` defines an OPA PMA status code used when a requested response cannot fit.
- `port_states_to_logical_state()` extracts logical port state from `struct opa_port_states`.
- `port_states_to_phys_state()` extracts physical port state from the same field.
- `enum opa_port_phys_state` defines IB-compatible and OPA-specific physical link states including offline and test.

## Control Flow
- This header has only inline field extraction helpers.
- Management code reads OPA PortInfo state fields, masks logical and physical subfields, and compares them against the enum values declared here.

## Dependencies
- Uses `struct opa_port_states` and OPA PortInfo masks supplied by RDMA OPA headers included elsewhere before use.
- Uses endian conversion macros for attribute and status constants.

## Integration Points
- `mad.h` includes this header, making these definitions available to `mad.c`.
- Port-state validation and transition logic in `mad.c` depends on the physical-state enum and extraction helpers.
- PMA/SMA dispatch in `mad.c` uses the attribute IDs and OPA PMA status code.

## Risks
- The header guard name `_LINUX_H` is generic and could collide with other headers if included in a broader context.
- Attribute IDs and state values are wire-visible; incorrect constants would break fabric-manager interoperability.
- Helpers assume `portphysstate_portstate` contains OPA mask-compatible bit layout.

## Test and Build Signals
- Build signals are successful inclusion through `mad.h` and availability of OPA mask definitions.
- Runtime validation appears through correct handling of OPA management attributes and port-state transitions in `mad.c`.
