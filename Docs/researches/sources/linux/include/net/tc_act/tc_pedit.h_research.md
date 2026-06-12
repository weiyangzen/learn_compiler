# Research: sources/linux/include/net/tc_act/tc_pedit.h

## Purpose
Defines private state and accessors for the TC pedit action, which edits packet fields using key/mask/value descriptions.

## Important APIs/data structures
`struct tcf_pedit_key_ex` pairs a header type with an edit command. `struct tcf_pedit_parms` stores key arrays, extended keys, action result, offset hint, key count, flags, and RCU lifetime. `struct tcf_pedit` embeds `struct tc_action`. Helpers include `is_tcf_pedit()`, `tcf_pedit_nkeys()`, `tcf_pedit_htype()`, `tcf_pedit_cmd()`, `tcf_pedit_mask()`, `tcf_pedit_val()`, and `tcf_pedit_offset()`.

## Control flow
Configuration installs arrays of edit keys under RCU. Execution iterates over keys, resolves header offsets, and applies command/mask/value edits. Offload and dump paths query the active key set through inline helpers.

## Dependencies
Depends on generic TC action APIs, UAPI pedit definitions, Linux integer types, RCU, and packet header parsing in implementation code.

## Integration points
Commonly paired with checksum, VLAN, MPLS, tunnel, and mirred actions. Hardware offload uses the accessors to translate edit operations to device rules.

## Risks
The header type defaults to network when extended keys are absent; callers must preserve legacy behavior. Indexes must stay within `tcfp_nkeys`. Offset and mask errors can corrupt packet headers.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_PEDIT`. Runtime signals include legacy and extended pedit tests, offload dumps, checksum repair after edits, and bounds validation for key arrays.
