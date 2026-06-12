# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api.c

## Purpose
`vcap_api.c` is the core implementation of the Microchip VCAP rule API. It turns client-supplied rule key/action fields into VCAP cache bitstreams, validates rules against the generated VCAP model and client callbacks, manages rule ordering and address allocation inside VCAP instances, reads and decodes hardware cache content back into client rules, and coordinates lookup enable/disable state for chained traffic-control style filters.

## Important APIs/Data Structures
- Public rule lifecycle APIs: `vcap_alloc_rule`, `vcap_val_rule`, `vcap_add_rule`, `vcap_get_rule`, `vcap_mod_rule`, `vcap_del_rule`, `vcap_del_rules`, `vcap_copy_rule`, and `vcap_free_rule`.
- Public field APIs: `vcap_rule_add_key_bit`, `vcap_rule_add_key_u32`, `vcap_rule_add_key_u48`, `vcap_rule_add_key_u72`, `vcap_rule_add_key_u128`, `vcap_rule_add_action_bit`, `vcap_rule_add_action_u32`, `vcap_rule_add_action_u72`, plus modify/get/remove helpers for selected fields.
- Lookup and chain APIs: `vcap_find_admin`, `vcap_chain_id_to_lookup`, `vcap_chain_offset`, `vcap_is_next_lookup`, `vcap_is_last_chain`, and `vcap_enable_lookups`.
- Counter APIs: `vcap_rule_set_counter_id`, `vcap_rule_set_counter`, `vcap_rule_get_counter`, and `vcap_get_rule_count_by_cookie`.
- Internal state includes `struct vcap_rule_internal`, `struct vcap_stream_iter`, `struct vcap_rule_move`, and a private `struct vcap_enabled_port`.
- Model lookup helpers map generated `struct vcap_info` tables to keysets, actionsets, fields, typegroups, and display names.

## Control Flow
Rule creation starts in `vcap_alloc_rule`, which checks callbacks, finds the target `vcap_admin` by chain id, reserves a unique id, initializes field lists, and returns the embedded client-facing `struct vcap_rule`. Clients add key/action fields, then `vcap_val_rule` derives or validates keysets/actionsets, asks the platform `validate_keyset` callback to choose a port-supported keyset, injects type fields and default fields, calculates rule size, and checks address capacity.

`vcap_add_rule` locks the admin, decides whether the rule is permanent, enabled, or disabled, inserts a duplicate into the ordered admin rule list, moves existing hardware rows when necessary, resets the counter, and either initializes the hardware area for disabled rules or encodes and writes the rule. Encoding walks each field bit-by-bit through `vcap_stream_iter`, skipping typegroup slots and writing key, mask, and action streams into `admin->cache`.

Readback flows through `vcap_get_rule` or debugfs callers into `vcap_decode_rule`. Enabled/permanent rules are read from hardware cache, matched to keysets/actionsets by typegroup and type-id checks, decoded into allocated client field nodes, and returned as a copy. Disabled rules are copied from stored software fields without hardware reads.

Deletion uses `vcap_fill_rule_gap` when removing a non-tail rule, moves following rows to close alignment gaps, initializes the vacated area, updates `last_used_addr`, and frees the stored rule.

## Dependencies
- Includes `vcap_api_private.h`, which brings in public and client headers.
- Depends on generated VCAP model enums/tables through `struct vcap_control->vcaps` and `->stats`.
- Depends on platform-supplied `struct vcap_operations` callbacks for keyset validation, default fields, cache read/write/erase, hardware update/init/move, and port information.
- Uses Linux list, mutex, allocation, netdevice, bit, and netlink extack facilities made available through the included headers.
- Includes `vcap_api_kunit.c` when `CONFIG_VCAP_KUNIT_TEST` is enabled, allowing KUnit to reach static helpers.

## Integration Points
- Ethernet drivers instantiate `struct vcap_control`, one or more `struct vcap_admin` objects, cache buffers, and callback operations, then use this API to offload filters.
- Traffic-control integration is visible through `vcap_set_tc_exterr`, which converts `enum vcap_rule_error` values into flow offload extack messages.
- Debugfs depends on `vcap_decode_rule`, keyset discovery, name lookup helpers, and counter cache state to render rules.
- Chained lookup enablement records per-port source and destination chain ids in each admin's `enabled` list and changes whether external-client rules are stored only in software or written to hardware.

## Risks
- Rule list/address manipulation is alignment-sensitive. Incorrect `size`, `sort_key`, `move.count`, or `last_used_addr` handling can corrupt hardware rows or leave stale initialized ranges.
- `vcap_add_rule` duplicates the rule into the admin list before hardware encoding; failures after insertion can leave partially inserted software state unless callers clean up.
- Field encoding relies on generated offsets, widths, typegroups, and `w32be` byte-order transforms. Model drift or wrong field types can produce silently wrong key/mask/action streams.
- Some helpers assume valid enum indexes after earlier validation; misuse with arbitrary key/action ids can index generated field arrays.
- Chain enable/disable state spans all admins and enabled-port lists. Missing locking around cross-admin scans can matter if callers mutate controls concurrently.

## Test/Build Signals
- This file exports many symbols with `EXPORT_SYMBOL_GPL`, so build failures surface quickly in VCAP clients using the public API.
- `CONFIG_VCAP_KUNIT_TEST` includes `vcap_api_kunit.c`, which tests iterator math, typegroups, key/action encoding, keyset discovery, rule validation/add/delete ordering, counters, lookup chaining, and key filtering.
- Runtime failures tend to appear as `pr_err` messages from validation/encoding paths, bad extack strings from TC validation, unexpected debugfs output, or incorrect hardware callback address/update sequences in platform tests.
