# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api_client.h

## Purpose
`vcap_api_client.h` is the client-facing API declaration layer for VCAP rule users. It exposes typed key/action field payloads, bit and counter helpers, and the functions used to allocate, validate, add, modify, delete, inspect, count, and chain VCAP rules.

## Important APIs/Data Structures
- `struct vcap_client_keyfield_ctrl` and `struct vcap_client_actionfield_ctrl` hold list linkage, field id, and field type.
- Key payload structs define value/mask storage for bit, 32-bit, 48-bit, 56-bit, 64-bit, 72-bit, 112-bit, and 128-bit keys.
- Action payload structs define value storage for the same widths.
- `struct vcap_client_keyfield_data` and `struct vcap_client_actionfield_data` wrap those payloads in unions.
- `struct vcap_client_keyfield` and `struct vcap_client_actionfield` are the nodes linked into `struct vcap_rule.keyfields` and `actionfields`.
- `enum vcap_bit` represents ternary bit matching or action values as `ANY`, `0`, or `1`.
- `struct vcap_counter` carries packet count and sticky-hit state.
- Function declarations cover lifecycle, field mutation, keyset/actionset selection, counters, chain helpers, name lookup, TC extack mapping, cleanup, and key filtering.

## Control Flow
Clients start with `vcap_alloc_rule`, then add key and action fields with typed helpers. They can force a keyset/actionset up front with `vcap_set_rule_set_keyset` or `vcap_set_rule_set_actionset`, or leave those as no-value markers and let validation derive compatible sets. `vcap_val_rule` is expected before `vcap_add_rule`, because it fills keyset/actionset metadata, injects type/default fields, and checks capacity.

After insertion, clients can fetch decoded copies with `vcap_get_rule`, modify fields on a copy, and call `vcap_mod_rule`. Rules can be removed individually with `vcap_del_rule` or by admin with `vcap_del_rules`. Counter helpers read, write, reset by cookie, or set a dedicated counter id. Lookup helpers let clients reason about chain offsets, next lookup eligibility, and whether a chain is the last lookup.

## Dependencies
- Includes Linux `types.h`, `list.h`, `netdevice.h`, and `net/flow_offload.h`.
- Includes `vcap_api.h` for rule/admin/control structures, model enums, field types, and error codes.
- Uses generated enum types indirectly through `vcap_api.h`.

## Integration Points
- VCAP clients such as traffic-control offload code include this header to create rules and add protocol-specific keys/actions.
- `vcap_set_tc_exterr` integrates rule validation failures with Linux flow offload extack reporting.
- `vcap_lookup_rule_by_cookie` and `vcap_get_rule_count_by_cookie` are intended for clients that track rules by higher-level filter cookies.
- `vcap_enable_lookups`, `vcap_is_next_lookup`, and `vcap_is_last_chain` support chained filter pipelines across VCAP lookups.
- Debugfs and KUnit also include this header to build and inspect client-shaped rules.

## Risks
- The typed add helpers only expose a subset of all field widths for public callers. Unsupported widths require implementation changes, not just model data.
- Clients must keep key/action field type consistent with the generated model field type. The implementation validates membership more than semantic type correctness.
- Rule copies returned from `vcap_get_rule` and `vcap_copy_rule` are owned by the caller and must be freed with `vcap_free_rule`.
- Calling modification or counter APIs on a rule that has not been validated or inserted can produce invalid hardware operations because internal address and size fields live outside this header.

## Test/Build Signals
- `vcap_api_kunit.c` exercises the declarations here through key/action add helpers, rule copy/add/delete paths, counter helpers, key filtering, and chain APIs.
- Compilation will fail if clients include this header without the generated model enums available through `vcap_api.h`.
- Runtime validation failures surface through negative errno returns and, for TC callers, extack messages populated by `vcap_set_tc_exterr`.
