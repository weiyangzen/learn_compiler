# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.h

## Purpose
This header defines the public SPAN/mirroring interface for Spectrum modules. It describes analyzer session parameters, trigger types, agent acquisition, trigger binding, analyzed port reference management, and ASIC-specific SPAN ops.

## Important APIs/Data Structures
`enum mlxsw_sp_span_session_id` maps logical mirror uses to hardware mirror trap sessions, currently buffer and sampling with a maximum of eight sessions. `struct mlxsw_sp_span_parms` carries resolved destination port, TTL, L2/L3 addresses, VLAN, policer, and session ID. `enum mlxsw_sp_span_trigger` distinguishes ingress, egress, tail drop, early drop, and ECN triggers. `struct mlxsw_sp_span_trigger_parms` contains span ID and probability rate. `struct mlxsw_sp_span_agent_parms` is the caller-facing input for acquiring a SPAN agent.

`struct mlxsw_sp_span_entry` is the exported session object shape, with destination device, ops, resolved parameters, refcount, and numeric ID. `struct mlxsw_sp_span_entry_ops` abstracts destination handling with capability, parameter computation, configure, and deconfigure callbacks. `struct mlxsw_sp_span_ops` abstracts ASIC-level init and policer base programming.

## Control Flow
Callers initialize SPAN with `mlxsw_sp_span_init()`, acquire a session through `mlxsw_sp_span_agent_get()`, bind that session to a trigger with `mlxsw_sp_span_agent_bind()`, optionally enable a trigger per traffic class, then unbind and put in reverse order. `mlxsw_sp_span_respin()` requests asynchronous recomputation of dynamic destinations when topology changes.

## Dependencies
The header includes Linux type, Ethernet, and refcount definitions and depends on `spectrum_router.h` for `union mlxsw_sp_l3addr`. It forward declares Spectrum device and port types and relies on netdevice types from included or transitive kernel headers.

## Integration Points
Switchdev uses `mlxsw_sp_span_respin()` after bridge/FDB/VLAN events. Trap and sampling code coordinate session IDs with mirror-to-CPU trap identifiers. Port setup and teardown paths use analyzed-port get/put and trigger enable/disable helpers when hardware mirroring is attached to specific ports.

## Risks
The API relies on balanced reference handling: every agent get must be paired with put, every analyzed-port get with put, and every bind with unbind. Trigger direction helpers must stay synchronized with `enum mlxsw_sp_span_trigger`, or buffer accounting and trigger enablement can be wrong.

## Test/Build Signals
Compilation verifies that all call sites agree on the opaque `mlxsw_sp_span_entry` and ops layouts. Runtime signals include successful SPAN resource occupancy reporting, valid mirror trap session IDs, and absence of warnings from unbalanced SPAN state during `mlxsw_sp_span_fini()`.
