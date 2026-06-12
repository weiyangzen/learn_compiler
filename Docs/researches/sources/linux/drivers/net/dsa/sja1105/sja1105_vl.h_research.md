# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_vl.h

## Purpose

This header declares the SJA1105 Virtual Link offload API used by the flow/flower code. It exposes redirect, delete, gate, and stats helpers when VL support is compiled in, and returns extack-backed `-EOPNOTSUPP` stubs otherwise.

## Important APIs/Data Structures

- `sja1105_vl_redirect()` offloads redirect-like VL forwarding for a cookie/key/port/destination set.
- `sja1105_vl_delete()` removes one port association from a VL rule and triggers table rebuilds.
- `sja1105_vl_gate()` offloads time-aware gate actions with base time, cycle time, and per-entry gate intervals.
- `sja1105_vl_stats()` reports flow stats for a VL rule.
- The header passes through `struct sja1105_private`, `struct sja1105_rule`, `struct sja1105_key`, `struct action_gate_entry`, `struct flow_stats`, and `struct netlink_ext_ack` from included driver/network headers.

## Control Flow

- With `CONFIG_NET_DSA_SJA1105_VL` enabled, flower offload code calls the concrete functions implemented in `sja1105_vl.c`.
- With VL support disabled, each inline function sets `"Virtual Links not compiled in"` in extack and returns `-EOPNOTSUPP`.
- The API is intentionally action-oriented: the caller supplies parsed key/action data, while the implementation handles rule storage and static config regeneration.

## Dependencies

- Includes `sja1105.h`, which provides the SJA1105 private state, rule/key structures, and broader DSA integration types.
- Depends on traffic-control action structures for gate entries and flow stats through included SJA1105/network headers.
- Uses `IS_ENABLED(CONFIG_NET_DSA_SJA1105_VL)` to make the same source callers compile in enabled and disabled builds.

## Integration Points

- SJA1105 flower/classifier code calls this interface for VL-specific actions.
- TAS code is indirectly affected because gate offload rebuilds global gating state and schedule tables.
- Static config reload and flow rule storage are hidden behind these APIs, giving callers a compact offload surface.

## Risks

- Disabled stubs must preserve caller expectations for extack and errno; otherwise users may see silent software fallback failures.
- The public API accepts many timing and key parameters, so implementation and caller must agree on units and ownership.
- `sja1105_vl_delete()` receives an existing rule pointer; caller must ensure the pointer is valid and still belongs to the flow block.

## Test/Build Signals

- Build signal: both VL-enabled and VL-disabled configurations should compile users of this header.
- Disabled-feature signal: redirect, delete, gate, and stats should all return `-EOPNOTSUPP` with an extack message when VL is not built.
- Enabled-feature signal: flower offload paths should link against `sja1105_vl.c` and exercise all four declared functions.

