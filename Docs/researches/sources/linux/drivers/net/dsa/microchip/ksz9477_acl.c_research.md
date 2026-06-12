# Research: sources/linux/drivers/net/dsa/microchip/ksz9477_acl.c

## Purpose

`ksz9477_acl.c` implements per-port Access Control List support for KSZ9477-family switches. It maintains a software cache of hardware ACL entries, builds Layer 2 match/action/processing records, sorts rule blocks by priority, handles complex rules that occupy multiple contiguous entries, writes entries to hardware using byte-enable semantics, and initializes/frees ACL state for each switch port.

## Important APIs and Data Structures

- Public APIs exported through `ksz9477.h` are `ksz9477_port_acl_init()`, `ksz9477_port_acl_free()`, `ksz9477_acl_remove_entries()`, `ksz9477_acl_write_list()`, `ksz9477_sort_acl_entries()`, `ksz9477_acl_action_rule_cfg()`, `ksz9477_acl_processing_rule_set_action()`, and `ksz9477_acl_match_process_l2()`.
- `enum ksz9477_acl_port_access` names the 18 cached bytes: access registers `0x00` through `0x0f` and byte-enable registers `0x10` and `0x11`.
- Mode and enable macros encode hardware rule types: disabled, L2 MAC, L3 IP, L4 TCP/UDP, L2 type/MAC/both, L3 IPv4 modes, and L4 protocol/port/sequence modes. This implementation currently builds L2 entries.
- Action macros encode priority mode and priority value, especially `KSZ9477_ACL_PM_REPLACE` and `KSZ9477_ACL_P_M`.
- `struct ksz9477_acl_entry`, `struct ksz9477_acl_entries`, and `struct ksz9477_acl_priv` are declared in `ksz9477.h` and used here as the per-port software ACL table.
- Internal helpers for table integrity include `ksz9477_acl_is_valid_matching_rule()`, `ksz9477_acl_get_cont_entr()`, `ksz9477_acl_update_linkage()`, `ksz9477_validate_and_get_src_count()`, `ksz9477_acl_move_entries()`, `ksz9477_get_next_block_start()`, `ksz9477_swap_acl_blocks()`, and `ksz9477_sort_acl_entr_no_back()`.

## Control Flow

Port setup calls `ksz9477_port_acl_init()`, which allocates `struct ksz9477_acl_priv`, marks all byte-enable bits so zeroed entries can be written, and calls `ksz9477_acl_write_list()` to push a predictable empty state to hardware. Freeing calls `ksz9477_acl_port_disable()`, releases the allocation, and clears the port pointer.

Flower add operations enter this file through `ksz9477_acl_match_process_l2()` and action helpers. `ksz9477_acl_match_process_l2()` obtains the next cached entry with `ksz9477_acl_get_init_entry()`, clears byte-enable bits, records cookie and priority, and builds one or two L2 match entries. If both source and destination MACs are requested, the first entry stores source MAC plus optional EtherType and links both matching entries in its RuleSet; the second entry stores destination MAC. If only one MAC or only EtherType is requested, one entry is built and linked to itself.

`ksz9477_acl_matching_rule_cfg_l2()` writes the L2 mode/enable byte, optional source/destination MAC bytes, and EtherType bytes through `ksz9477_acl_set_reg()`. `ksz9477_acl_set_reg()` updates the correct byte-enable bit for each modified access byte, which is critical because hardware ACL writes are selective.

`ksz9477_acl_action_rule_cfg()` writes priority action bytes. With `force_prio` it uses replace mode and the requested traffic class; otherwise it disables ACL priority action. It currently does not configure forwarding-map or VLAN-PCP remapping. `ksz9477_acl_processing_rule_set_action()` writes the first rule number/action linkage, and `ksz9477_acl_processing_rule_add_match()` sets RuleSet bits in bytes `0x0e` and `0x0f`.

Before writing, `ksz9477_sort_acl_entries()` backs up the cache and calls `ksz9477_sort_acl_entr_no_back()`. Sorting operates on blocks rather than individual entries because complex rules require contiguous entries. It finds valid blocks, compares priorities, swaps blocks by moving contiguous ranges, updates action and RuleSet linkage, and restores the backup if any integrity check fails.

Deletion uses `ksz9477_acl_remove_entries()`: it finds the first entry with a matching flower cookie, determines the contiguous block size, shifts later entries down, zeroes the freed tail entries, marks their byte-enable bytes as `0xff` so hardware can be cleared, and decreases `entries_count`.

Hardware synchronization uses `ksz9477_acl_write_list()`. It enables ACL processing and ACL priority classification first, iterates over all cached entries, writes active entries and tail entries that need clearing, waits for hardware write/read done bits through `ksz9477_acl_wait_ready()`, clears cached byte-enable markers after removed entries are cleaned in hardware, and disables ACL processing when no entries remain.

## Dependencies

This file depends on `linux/bitops.h`, `ksz9477.h`, `ksz9477_reg.h`, and `ksz_common.h`. It uses kernel helpers including `FIELD_PREP()`, `FIELD_GET()`, `BIT()`, `GENMASK()`, `hweight16()`, `find_first_bit()`, `find_last_bit()`, `regmap_read_poll_timeout()`, `kzalloc_obj()`, `kfree()`, `memcpy()`, `memset()`, and device logging. Register I/O goes through common KSZ helpers such as `ksz_pwrite8()` and `ksz_prmw8()`.

## Integration Points

- `ksz9477.c` calls `ksz9477_port_acl_init()` during each port setup and `ksz9477_port_acl_free()` during teardown through common driver paths.
- `ksz9477_tc_flower.c` calls `ksz9477_acl_match_process_l2()`, `ksz9477_acl_action_rule_cfg()`, `ksz9477_acl_processing_rule_set_action()`, `ksz9477_sort_acl_entries()`, `ksz9477_acl_write_list()`, and `ksz9477_acl_remove_entries()`.
- Hardware register offsets are tied to the KSZ9477 port ACL register map and byte-enable behavior from `ksz9477_reg.h`.
- Per-port ACL ownership is stored through `dev->ports[port].acl_priv`, so common port lifecycle must initialize it before TC offload use.

## Risks

- The hardware table has only 16 entries. Complex source-and-destination MAC rules consume two entries, so capacity exhaustion is easy and must be checked by callers.
- RuleSet fragmentation is explicitly unsupported; the code rejects non-contiguous complex rules and linkage patterns where secondary entries also contain linkage.
- Sorting and moving entries rewrite action indexes and RuleSet bits. A bug in linkage updates could make a match point at the wrong action or lose part of a complex rule.
- `ksz9477_acl_write_list()` enables ACL before writing entries. If a write fails mid-list, hardware may temporarily contain a partially synchronized ACL table.
- Removed entries rely on byte-enable bytes `0x10` and `0x11` being set to force zero writes to hardware. If cached byte-enable state is wrong, stale hardware rules can remain active.
- Initialization allocates ACL state for every port; failure disables ACL support for that port and later flower offloads return unsupported.
- L3/L4 constants exist, but this file currently implements only L2 construction. Extending it must update validation, entry sizing, and TC parsing together.

## Test and Build Signals

- Build signals include successful compilation of `ksz9477_acl.c` with the KSZ common driver, confirming ACL structure declarations and register macros match.
- Functional tests should add and delete flower rules with EtherType-only, source MAC, destination MAC, and source-plus-destination MAC matches, checking that entry counts and hardware writes stay bounded.
- Priority ordering tests should add rules with different `cls->common.prio` values and verify the software cache sorts blocks correctly without corrupting complex linkage.
- Deletion tests should remove rules by cookie and confirm tail entries are cleared in hardware, especially after deleting a two-entry rule.
- Error-path tests should exercise entry exhaustion, invalid fragmented RuleSet cache state, hardware write timeouts, and ACL init allocation failure.
