# Research: sources/linux/drivers/infiniband/hw/hfi1/mad.h

## Purpose
`mad.h` defines HFI1/OPA management datagram constants, packed wire structures, congestion-control data layouts, buffer-control helpers, and prototypes shared by `mad.c` and other HFI1 code. It centralizes OPA-specific management definitions that complement RDMA core headers.

## Important APIs and Data Structures
- OPA trap constants identify notices for GID, multicast, path, port state, link integrity, buffer overrun, flow watchdog, capability, system GUID, bad keys, and link width downgrade events.
- `struct opa_mad_notice_attr` models the OPA Notice attribute and contains union layouts for trap-specific detail payloads.
- `struct ib_pma_portcounters_cong` defines an IB PMA congestion-related counter payload.
- Congestion structures include internal and wire log events, `struct opa_hfi1_cong_log`, congestion setting attributes, congestion setting shadows, CCT entries, `struct cc_table_shadow`, and RCU `struct cc_state`.
- Buffer-control, SC-to-VL, aggregate modifier, error-info, and counter-mask macros encode OPA management attribute semantics.
- Exported prototypes include `hfi1_event_pkey_change()`, `hfi1_handle_trap_timer()`, `tx_link_width()`, `get_xmit_wait_counters()`, and `clear_linkup_counters()`.
- Inline helpers `get_link_speed()` and `convert_xmit_counter()` support PMA transmit-wait counter conversion.

## Control Flow
- This header does not implement runtime flow beyond inline conversion helpers.
- `get_link_speed()` converts active link-speed encoding into the integer factor used by transmit-wait conversion.
- `convert_xmit_counter()` converts TXE-cycle transmit-wait counts into flit-time units using active width and speed factors.
- The packed structures and macros are consumed by `mad.c` dispatch paths when reading or writing SMA/PMA payloads.

## Dependencies
- Includes RDMA PMA, OPA SMI, and OPA PortInfo headers, plus `opa_compat.h`.
- Depends on OPA constants such as `OPA_MAX_SLS`, `OPA_MAX_VLS`, MAD data sizes, and mask definitions from RDMA headers.
- Uses kernel endian types and packed structure attributes.

## Integration Points
- `mad.c` uses this header as its primary local contract for OPA management attributes and counter conversion.
- Other HFI1 files can call exported MAD helper prototypes without depending on the large `mad.c` implementation.
- Fabric-management compatibility depends on these layouts matching OPA wire formats exactly.

## Risks
- Packed structures must remain byte-for-byte compatible with OPA/IB management specifications; field reordering or type changes would break wire protocol handling.
- Duplicate macro names such as repeated OPA VL arbitration constants increase the chance of inconsistent future edits.
- Integer conversion helpers avoid floating point; width, speed, and factoring constants must remain aligned with counter semantics in `mad.c`.
- Any change to congestion table capacities affects both MAD validation and active `cc_state` sizing.

## Test and Build Signals
- Build signals include successful compilation of `mad.c` and any external callers of the exported prototypes.
- Static checks should verify no packed wire structures gain padding unexpectedly.
- Runtime signals are correct fabric-manager interpretation of notice, PMA, congestion, buffer-control, and PortInfo payloads.
