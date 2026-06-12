# Research: sources/linux/include/net/tc_act/tc_tunnel_key.h

## Purpose
Defines private state and helpers for the TC tunnel_key action, which sets or releases tunnel metadata on packets.

## Important APIs/data structures
`struct tcf_tunnel_key_params` stores RCU lifetime, tunnel-key action, TC action result, and encapsulation metadata destination. `struct tcf_tunnel_key` embeds `struct tc_action`. Helpers include `is_tcf_tunnel_set()`, `is_tcf_tunnel_release()`, `tcf_tunnel_info()`, and `tcf_tunnel_info_copy()`.

## Control flow
Configuration creates metadata describing tunnel parameters. Execution either attaches metadata to the skb or releases existing metadata. Accessors read protected parameters while the action lock is held; copy helper duplicates tunnel info including variable options.

## Dependencies
Depends on generic TC action APIs, UAPI tunnel key definitions, destination metadata, IP tunnel info, RCU, and memory allocation.

## Integration points
Used before tunnel transmit devices and by hardware offload to convert TC tunnel metadata into encapsulation rules.

## Risks
Accessors assume `CONFIG_NET_CLS_ACT` and action-lock protection. `tcf_tunnel_info()` assumes encapsulation metadata is present for set actions. Copy sizing must include `options_len` to avoid truncating tunnel options.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_TUNNEL_KEY`. Runtime signals include tunnel set/release tests, option copy validation, offload dumps, and metadata lifetime during action replacement.
