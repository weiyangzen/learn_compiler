# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api.h

## Purpose
`vcap_api.h` is the foundational public contract for the Microchip VCAP API. It defines chain-id ranges, core model descriptors, rule/admin/control objects, cache command types, error codes, and the callback interface that a platform driver must provide for the generic VCAP implementation.

## Important APIs/Data Structures
- Chain constants such as `VCAP_CID_LOOKUP_SIZE`, ingress lookup chains, prerouting chains, ingress stage 2 chains, and egress chains partition the filter chain namespace.
- `enum vcap_user` identifies rule owners and separates internal users such as PTP/MRP/CFM/VLAN/QOS from external TC-style users.
- `struct vcap_statistics` stores display names for keysets, actionsets, keys, and actions.
- `struct vcap_field`, `struct vcap_set`, `struct vcap_typegroup`, and `struct vcap_info` describe generated VCAP model metadata.
- `enum vcap_field_type`, `struct vcap_cache_data`, `enum vcap_selection`, and `enum vcap_command` define how encoded rule data is represented and moved to or from hardware.
- `struct vcap_admin` describes one hardware VCAP instance and owns its rules, enabled ports, mutex, valid address range, byte-order mode, direction, and cache buffers.
- `struct vcap_rule` is the client-visible rule object embedded inside `struct vcap_rule_internal`.
- `struct vcap_operations` is the mandatory callback surface used by `vcap_api.c`.
- `struct vcap_control` groups callbacks, generated model data, statistics, and the admin list.

## Control Flow
This header has no executable flow, but its structures define the runtime flow used by `vcap_api.c`. A client constructs a `vcap_control` with model tables and callbacks, links `vcap_admin` instances into `vcap_control.list`, allocates rules into a selected chain, fills the rule's key and action lists, and lets the implementation validate, encode, write, read, or delete rules through the callback hooks.

The `vcap_operations` callbacks are invoked in a fixed pattern by the implementation: `validate_keyset` selects a port-compatible keyset, `add_default_fields` appends implicit match fields, cache helpers move encoded streams between software and hardware cache registers, block helpers initialize, update, or move VCAP rows, and `port_info` emits per-port debugfs information.

## Dependencies
- Includes Linux `types.h`, `list.h`, and `netdevice.h`.
- Includes `vcap_ag_api.h`, the generated API model that supplies VCAP type, keyset, actionset, key, and action enums referenced by the structures.
- Is included by `vcap_api_client.h`, `vcap_api_private.h`, and `vcap_api_debugfs.h`.

## Integration Points
- Platform drivers integrate by filling `struct vcap_operations`, allocating cache arrays in each `struct vcap_admin`, and registering admins in `struct vcap_control.list`.
- Client-facing rule operations use the chain id constants to decide which VCAP instance receives a rule.
- Debug and statistics paths use `struct vcap_statistics` names and `struct vcap_output_print`.
- TC offload users consume `enum vcap_rule_error` through the client helper that maps errors to extack messages.

## Risks
- Chain id constants are semantic ABI for clients. Changing them can redirect rules to the wrong stage or break lookup chaining.
- `struct vcap_info` fields must match the generated model arrays; mismatched sizes, null maps, or wrong subword counts break validation and encoding.
- `struct vcap_admin` embeds synchronization and address state. Drivers must initialize lists, mutexes, cache pointers, address bounds, and direction flags consistently before use.
- Callback omissions are rejected by `vcap_api_check`, but callbacks with wrong hardware semantics can still corrupt cache streams or row moves.

## Test/Build Signals
- Compile-time users include the implementation, debugfs wrapper, private helpers, client API declarations, and KUnit files.
- `vcap_api_check` in `vcap_api.c` validates that the callback slots declared here are populated.
- KUnit fixtures build `struct vcap_control`, `struct vcap_admin`, and `struct vcap_operations` instances from this header to exercise rule lifecycle and encoding behavior.
