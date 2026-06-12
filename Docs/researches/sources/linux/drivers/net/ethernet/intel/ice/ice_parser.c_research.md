# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_parser.c

## Purpose

`ice_parser.c` builds the software parser model from DDP/package sections, provides table lookup utilities used by the runtime parser, exposes parser lifecycle and run APIs, supports mutable DVM/tunnel parser settings, and converts parser results into FXP profiles for switch, ACL, Flow Director, and RSS blocks.

## Important APIs/Data Structures

- `ice_parser_create()` allocates `struct ice_parser` and loads every parser-related table from package sections.
- `ice_parser_destroy()` frees all parser tables and the parser object.
- `ice_parser_run()` resets runtime state, copies a packet, and delegates execution to `ice_parser_rt_execute()`.
- `ice_parser_dvm_set()`, `ice_parser_vxlan_tunnel_set()`, `ice_parser_geneve_tunnel_set()`, and `ice_parser_ecpri_tunnel_set()` mutate Boost TCAM entries for VLAN mode and UDP tunnel ports.
- `ice_parser_profile_init()` creates `struct ice_parser_profile` field vectors and key-builder flags from a parser result plus packet/mask buffers.
- Table match helpers include `ice_pg_cam_match()`, `ice_pg_nm_cam_match()`, `ice_bst_tcam_match()`, `ice_bst_tcam_search()`, `ice_ptype_mk_tcam_match()`, `ice_flg_redirect()`, and `ice_xlt_kb_flag_get()`.
- Internal table types include IMEM, metadata init, parse graph CAM/spill/no-match, Boost TCAM, labels, PTYPE marker TCAM, marker groups, protocol groups, flag redirect, and XLT key builders.

## Control Flow

Parser construction starts with `ice_parser_create_table()`, which enumerates package sections with `ice_pkg_enum_entry()`, maps section types to entry sizes through `ice_parser_sect_item_get()`, allocates a fixed-size table, and calls a section-specific parser for each entry. Most parser functions decode packed bitfields with `FIELD_GET()` into C structs, optionally dumping parsed state when `ICE_DBG_PARSER` is enabled.

`ice_parser_create()` loads tables in dependency order: IMEM, metadata init, parse graph CAM tables, Boost TCAM and labels, PTYPE marker TCAM, marker/protocol groups, flag redirect, and XLT key builders for SW/ACL/FD/RSS. If any load fails, it calls `ice_parser_destroy()` to release partial state and returns the error pointer.

Lookup helpers implement parser behavior support. Parse graph exact and no-match lookups compare valid key payloads. Boost and marker PTYPE TCAM lookups use the local ternary matcher. Flag redirect maps internal parser flags to packet flags, and XLT key builders condense packet flags into 16-bit block-specific flags.

DVM and tunnel helpers search Boost label entries by semantic label type, then rewrite key/key-inverse bytes. DVM toggles DVM and SVM entries in opposite directions. Tunnel setters find empty or matching UDP port slots for VXLAN, Geneve, or UDP eCPRI labels.

Profile generation selects block-specific flags and default masks, walks packet offsets with non-zero mask bytes, finds the nearest parsed protocol offset, and emits up to `ICE_PARSER_FV_MAX` field vectors.

## Dependencies

- Includes `ice_common.h`, which provides package-section enumeration, device logging, parser constants, allocation helpers, debug helpers, and hardware types.
- Shares all parser table and result definitions with `ice_parser.h`.
- Calls runtime APIs from `ice_parser_rt.c`.
- Uses Linux helpers including `kzalloc`, `kfree`, `ERR_PTR`, `IS_ERR`, `FIELD_GET`, `GENMASK`, `BIT`, `BIT_ULL`, `memcmp`, `memcpy`, `memset`, `strstarts`, `set_bit`, and `test_bit`.

## Integration Points

- The parser object is a software mirror of package parser tables and is consumed by `ice_parser_rt.c` for packet parsing.
- Tunnel and VLAN mode updates let runtime configuration alter parser recognition without reloading the whole package.
- `ice_parser_profile_init()` bridges parser output into FXP profile programming for switch/ACL/FD/RSS pipeline blocks.
- Debug dump helpers integrate with `ice_debug()`/device logging for parser table and result diagnosis.

## Risks

- Table parsing is highly layout-sensitive; wrong section entry sizes, bit offsets, endian assumptions, or package format changes can silently corrupt parser state.
- Many parsers use raw unaligned-looking casts from `u8 *` to integer pointers; this depends on architecture and package buffer alignment behavior.
- `ice_parser_destroy()` assumes `psr` is valid; callers should not pass `NULL`.
- Tunnel delete matching uses an OR comparison on high/low port bytes, which can match partially equal slots rather than requiring both bytes.
- `ice_parser_profile_init()` reads `u16` values from packet and mask buffers by casting byte pointers and relies on `buf_len - 1` loop bounds; callers must pass valid buffers and lengths.
- Default key-builder flag masks are hard-coded rather than learned from DDP, as noted by the source comment.

## Test/Build Signals

- Build coverage should include parser enabled configurations and catch missing section IDs, struct fields, or helper definitions.
- Unit-style tests can feed known package-section bytes into parse helpers and verify decoded structs.
- Runtime parser tests should compare `ice_parser_run()` output against expected PTYPE, protocol offsets, and flags for representative packets.
- Configuration tests should cover DVM/SVM toggling and adding/removing VXLAN, Geneve, and eCPRI UDP ports.
- Profile tests should verify field-vector limits, nearest-protocol selection, block-specific flags, and invalid block handling.
