# Research: sources/linux/drivers/scsi/isci/port.h

## Purpose

`port.h` defines the ISCI port object contract. It describes logical port state, request accounting, phy membership, hardware register handles, not-ready reasons, and the public functions used by port configuration, remote device management, and libsas callbacks.

## Important APIs/Data Structures

- `struct isci_port` stores the owning host, remote-device list, state bits, hard-reset status, `sci_base_state_machine`, logical/physical port indexes, active/enabled phy masks, dummy scheduler resource identifiers, request/device counters, hang-detection users, not-ready reason, phy table, timer, and MMIO register pointers.
- `enum isci_status` is a small driver-level lifecycle enum distinct from `enum sci_status`.
- `enum sci_port_not_ready_reason_code` documents reasons surfaced when a port leaves I/O-ready behavior.
- `struct sci_port_end_point_properties` and `struct sci_port_properties` package local/remote SAS addresses, protocols, port index, and phy mask.
- `enum sci_port_states`, generated from `PORT_STATES`, defines stopped, stopping, ready, ready substates, resetting, and failed.
- Inline helpers include `sci_port_decrement_request_count`, which warns on underflow, and `sci_port_active_phy`, which tests active phy membership.
- Exported functions cover construction, start/stop, phy add/remove, transport setup, link detection/up/down, property queries, I/O accounting, broadcast change, phy assignment validation, SAS address queries, hang detection, libsas port formed/deformed callbacks, hard reset, and ATA readiness.

## Control Flow

- This header does not implement the port state machine, but its enum order and function prototypes define the legal control surface used by `port.c`.
- Callers are expected to construct a port, assign phys through configuration, start the port, then react to link events and I/O lifecycle operations through the declared functions.
- The header makes request accounting explicit: start paths increment in `port.c`, while completion paths use the inline decrement guard.
- Hard-reset and libsas callbacks are part of the same public surface, so transport-layer and SCSI error-handling flows converge on this interface.

## Dependencies

- Includes `<scsi/libsas.h>` for libsas types, plus `isci.h`, `sas.h`, and `phy.h` for driver-local host, SAS address/protocol, and phy definitions.
- The `SCI_MAX_PHYS` dimension and `enum sci_status` are expected from included driver headers.
- The register pointer fields depend on register layout types from `registers.h`, even though this header does not include it directly in the shown source.

## Integration Points

- `port.c` is the implementation of nearly all prototypes and the only file in this subset that consumes every major field of `struct isci_port`.
- `port_config.c` uses the assignment, link, and phy-management APIs to build port topology.
- `remote_device.c` uses the port pointer stored in each remote device to start/complete I/O and derive link speed/properties.
- `registers.h` types embedded in `struct isci_port` tie the abstract port object to concrete SCU scheduler and VIIT MMIO areas.

## Risks

- The structure mixes software state, libsas integration state, and raw MMIO pointers; partial initialization can fail later in hardware paths.
- `logical_port_index == SCIC_SDS_DUMMY_PORT` is an invalid-port sentinel, so callers must not treat all constructed ports as usable.
- The request-count helper warns but does not repair count mismatch. Callers still need strict pairing of start and completion operations.
- State enum order must remain consistent with the state tables in `port.c`; changing it without updating those tables would silently misroute handlers.
- The active/enabled phy mask split is easy to misuse: active describes link membership, while enabled tracks resumed phys.

## Test/Build Signals

- Header build signals are mostly compile-time: all users must agree on struct layout, enum values, and prototypes.
- Useful validation includes building files that include this header with `SCI_MAX_PHYS`, register types, and `enum sci_status` visible.
- Runtime indicators come from the `port.c` implementation: warnings for invalid states, request-count underflow, and invalid phy assignments.
- No standalone test hooks are defined here.
