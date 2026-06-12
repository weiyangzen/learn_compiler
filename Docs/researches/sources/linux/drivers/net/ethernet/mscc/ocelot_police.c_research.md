# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_police.c

## Purpose

This file programs Ocelot hardware policers and validates Linux flow police actions for hardware offload. It supports generic policer configuration plus per-port policer add/delete helpers used by tc matchall and flower VCAP offloads.

## Important APIs/Data Structures

- `qos_policer_conf_set()` converts `struct qos_policer_conf` into ANA policer mode, PIR/CIR rate/burst, and state registers.
- `ocelot_policer_validate()` checks flow action semantics before hardware offload.
- `ocelot_port_policer_add()` and `ocelot_port_policer_del()` configure port policers indexed from `POL_IX_PORT`.
- Constants define hardware rate modes, policer index bases, and the default Ocelot policer order.

## Control Flow

`qos_policer_conf_set()` starts from the requested mode and computes hardware units. Line/data-rate modes convert kbps to 33 1/3 kbps units and bytes to 4096-byte burst units, with optional dual leaky bucket CIR settings and coupling. Frame-rate mode chooses high or low frame-rate units based on PIR. Disabled mode programs maximum rate with zero burst. The function validates converted values against hardware bit widths and burst maxima, then writes mode, PIR, PIR state, CIR, and CIR state registers.

Validation requires exceed action to be drop, conform action to be pipe or accept, accept to be the last action, no peakrate/avrate/overhead, and no packets-per-second mode. Port add converts bytes-per-second to kbps, programs a data-rate policer for the port index, and enables port policing with the default policer order. Port delete disables that policer and clears the enable bit while preserving order.

## Dependencies

The file depends on `ocelot_police.h`, Ocelot ANA register macros, flow action APIs, extack reporting, and Ocelot indexed register helpers.

## Integration Points

`ocelot_net.c` uses port policer add/delete for matchall offloads. `ocelot_flower.c` uses `ocelot_policer_validate()` and embeds converted VCAP policer settings in filters. Hardware VCAP policer indexes are selected in the flower parser; port policers are selected here.

## Risks

The unit conversions round up and clamp only after conversion, so boundary values need hardware-aware testing. Packet-per-second police actions are rejected even though frame-rate mode exists in the lower-level config API, so flow offload support is narrower than the hardware helper. Disabled mode relies on maximum PIR with zero burst matching hardware semantics.

## Test/Build Signals

Build signals include ANA policer macros and flow action definitions. Runtime signals include `tc filter ... matchall action police` accepted for supported byte-rate drop policies, clear extack rejection for unsupported police options, correct `ANA_PORT_POL_CFG` enable behavior, and traffic rate limiting matching configured kbps/burst values.
