# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.c

## Purpose

`rvu_npc_hash.c` implements two related NPC hash features. The first is hash extraction for IPv6 source/destination fields, allowing 128-bit IPv6 addresses to be represented as 32-bit Toeplitz hash values in MCAM keys when the active MKEX profile and hardware support it. The second is exact-match DMAC filtering, which maintains hardware exact-match MEM/CAM tables, per-entry software records, and MCAM drop rules that enforce exact-match results.

## Important APIs and Data Structures

- Toeplitz helpers: `rvu_npc_wide_extract()`, `rvu_npc_lshift_key()`, `rvu_npc_toeplitz_hash()`, and public `npc_field_hash_calc()` compute field hashes from hardware secret keys, masks, and result controls.
- Hash extraction setup: `npc_config_secret_key()`, `npc_program_mkex_hash()`, `npc_update_field_hash()`, and `rvu_mbox_handler_npc_get_field_hash_info()` program and report hash configuration.
- Exact-match table setup: `rvu_npc_exact_init()`, `rvu_exact_config_secret_key()`, `rvu_exact_config_search_key()`, `rvu_exact_config_table_mask()`, and `rvu_exact_config_result_ctrl()` initialize hardware and software resources.
- Exact-match allocation: `rvu_npc_exact_alloc_table_entry()` first tries the hash-indexed multi-way MEM table, then falls back to the fully associative CAM table.
- Exact-match lifecycle: `rvu_npc_exact_add_table_entry()`, `rvu_npc_exact_update_table_entry()`, `rvu_npc_exact_del_table_entry_by_id()`, `rvu_npc_exact_reset()`, and public MAC address handlers add, update, delete, reset, and clean up entries.
- Promiscuous/drop control: `rvu_npc_exact_promisc_enable()`, `rvu_npc_exact_promisc_disable()`, `rvu_npc_exact_drop_rule_to_pcifunc()`, and drop-rule map helpers coordinate exact filtering with MCAM drop rules.
- Central data structures are `struct npc_exact_table` and `struct npc_exact_table_entry`, declared in `rvu_npc_hash.h`.

## Control Flow

For hash extraction, `npc_config_secret_key()` writes fixed Toeplitz keys for each NPC interface when `npc_hash_extract` is supported. `npc_program_mkex_hash()` scans IPv6 LDATA extractors for source and destination offsets that extract four bytes; those extractors are switched to use hash mode and associated HASH_CFG, MASK, and RESULT_CTRL registers are programmed. During flow installation, `npc_update_field_hash()` reads hash info, computes the same hash in software for requested IPv6 addresses, and updates the MCAM entry with the 32-bit hash instead of the full address.

For exact-match, `rvu_npc_exact_init()` exits early on CN20K, missing NPC block, unsupported hardware, or MKEX profiles without exact-result nibbles. If supported, it allocates `struct npc_exact_table`, reads MEM ways/depth and CAM depth from `NPC_AF_CONST3`, allocates bitmaps, initializes lists and mutexes, programs exact-match secrets/search/mask/result controls, computes per-CGX-LMAC channel match values, records drop-rule metadata, and installs disabled MCAM drop rules via `npc_install_mcam_drop_rule()`.

Adding an exact MAC entry computes a hash over channel/type/MAC metadata using the exact table mask and hash controls. The allocator tries each MEM way at the hash index, falls back to CAM if all ways are full, writes a packed table entry to the hardware table, assigns a sequence ID, and links a `npc_exact_table_entry` into both global and per-table lists. Command-installed rules update a per-drop-rule count and may enable the matching MCAM drop rule.

Updating an exact MAC can be in-place only if a MEM-table entry hashes to the same index with the new MAC. Otherwise higher-level handlers delete and re-add the entry. Deletion removes list nodes, updates command counts, possibly disables the drop rule, clears the hardware MEM/CAM slot, frees the table bitmap bit, frees the sequence ID, and releases the software record.

## Dependencies

This file uses register macros from `rvu_reg.h` and `npc.h`, flow helpers from `rvu_npc_fs.h`, exact/hash declarations from `rvu_npc_hash.h`, CGX mapping helpers from `cgx.h`, and common RVU/NIX helpers for PF decoding, LMAC mapping, channel computation, and MCAM default index lookup.

It relies on `rvu_npc.c` and `rvu_npc_fs.c` for MCAM drop-rule installation, MCAM entry enable/disable by index, field updates, and default unicast index lookup. It also uses kernel bitmap, list, mutex, debugfs, firmware include context, and Ethernet address utilities.

## Integration Points

- `rvu_npc_init()` calls `npc_config_secret_key()` and MKEX profile programming calls `npc_program_mkex_hash()`.
- `npc_update_flow()` calls `npc_update_field_hash()` at flow installation time.
- Mailbox/debug consumers can call `rvu_mbox_handler_npc_get_field_hash_info()` to retrieve current hash keys/masks/controls.
- CGX MAC address mailbox handlers call `rvu_npc_exact_mac_addr_set()`, `add()`, `del()`, `update()`, and `reset()` when exact-match filtering is enabled.
- Promiscuous mode toggles exact-match enforcement by enabling or disabling per-LMAC MCAM drop rules.

## Risks

- The Toeplitz software hash must match hardware bit ordering exactly. Any key packing, shift, mask, or endian change can make software-programmed MCAM hashes fail to match hardware extraction.
- Fixed secret keys are compiled in. That is intentional for deterministic hardware/software agreement but means all interfaces use known keys.
- Hash extraction only handles the expected IPv6 source/destination extractor shape. Other partial IPv6 extraction profiles may be treated as non-hash or produce unsupported flow behavior.
- Exact-match MEM update cannot move entries when the hash index changes; callers must fall back to delete/add and preserve sequence/index semantics.
- Locking spans table lists, bitmaps, and calls that may enable MCAM rules. There are deliberate unlock/relock patterns in reset/delete flows that must avoid stale pointers.
- Error paths after hardware table writes but before list insertion or drop-rule update must deallocate table slots or risk leaks.
- The exact-match code is disabled for CN20K, so shared callers must respect `rvu_npc_exact_has_match_table()`.

## Test and Build Signals

- Build should cover 128-bit arithmetic support in `rvu_npc_wide_extract()` and format warnings in debug messages.
- Hash extraction tests should compare `npc_field_hash_calc()` against hardware-reported hashes for IPv6 SIP/DIP filters, with masks and result offsets applied.
- Exact-match tests should cover initialization gating, MEM-way allocation, CAM fallback, duplicate/full-table behavior, sequence ID reuse, update same-hash and changed-hash paths, delete/reset by pcifunc, and promisc enable/disable.
- Integration tests should verify that exact-match drop rules are installed disabled, become enabled when the first command MAC rule is added, and are disabled again when the last command rule is deleted or promisc mode is enabled.
