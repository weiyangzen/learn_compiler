# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_flow.c

## Purpose

`ice_flow.c` converts logical flow/RSS descriptions into flexible-pipeline profile definitions and VSI associations. It validates packet segment headers, maps requested fields to protocol extraction sequence entries, derives PTYPE bitmaps, creates/removes flow profiles and entries, and manages RSS configuration lists including symmetric RSS behavior.

## Important APIs and Data Structures

Exported APIs include `ice_flow_add_prof()`, `ice_flow_rem_prof()`, `ice_flow_set_parser_prof()`, `ice_flow_add_entry()`, `ice_flow_rem_entry()`, `ice_flow_set_fld()`, `ice_flow_add_fld_raw()`, `ice_flow_rem_vsi_prof()`, `ice_rem_vsi_rss_list()`, `ice_rem_vsi_rss_cfg()`, `ice_add_rss_cfg()`, `ice_rem_rss_cfg()`, `ice_add_avf_rss_cfg()`, `ice_set_rss_cfg_symm()`, `ice_replay_rss_cfg()`, `ice_get_rss_cfg()`, and `ice_rss_update_raw_symm()`.

The file-local `ice_flow_field_info` table maps each `enum ice_flow_field` to a protocol header, bit offset, size, and optional mask. `struct ice_flow_prof_params` is used internally to build PTYPE bitmaps, extraction sequence words, masks, and GTP attributes before calling `ice_add_prof()`.

RSS state is tracked through `struct ice_rss_cfg` entries in `hw->rss_list_head`. Flow profiles and entries use `struct ice_flow_prof` and `struct ice_flow_entry` from `ice_flow.h`.

## Control Flow

For generic profile creation, callers set fields in `struct ice_flow_seg_info` using `ice_flow_set_fld()` or `ice_flow_add_fld_raw()`, then call `ice_flow_add_prof()`. The function validates segment counts and mutually exclusive L3/L4 headers, allocates a profile, computes matching PTYPEs with `ice_flow_proc_seg_hdrs()`, builds extraction sequences with `ice_flow_create_xtrct_seq()`, and delegates hardware profile creation to `ice_add_prof()`.

Entries are added with `ice_flow_add_entry()`. The code validates the VSI, finds the profile, associates the profile to the VSI using `ice_add_prof_id_flow()`, allocates a software entry, and returns a pointer-derived handle. `ice_flow_rem_entry()` removes that software entry; profile-level teardown removes entries and calls `ice_rem_prof()`.

RSS configuration starts at `ice_add_rss_cfg()`. It builds one or two segments based on header type, fills fields from `hash_flds`, searches for reusable profiles, disassociates conflicting profiles for the same VSI, creates or reuses a profile, configures symmetric hash registers if needed, associates the profile to the VSI, and records the RSS config in `hw->rss_list_head`.

`ice_rem_rss_cfg()`, `ice_rem_vsi_rss_cfg()`, and `ice_rem_vsi_rss_list()` remove RSS hardware associations and software list entries. `ice_replay_rss_cfg()` re-applies stored RSS configs after reset-like events. `ice_set_rss_cfg_symm()` rebuilds eligible VSI RSS configs with a new symmetry setting.

## Dependencies

This file includes `ice_common.h`, `ice_flow.h`, and `<net/gre.h>`. It depends on PTYPE bitmap tables such as `ice_ptypes_ipv4_ofos`, `ice_ptypes_gtpu`, and `ice_ptypes_pfcp_session`, protocol IDs from parser/DDP headers, Linux bitmap helpers, list/mutex/devm allocation APIs, and hardware register macros for RSS symmetry registers.

It depends heavily on `ice_flex_pipe.c` APIs: `ice_add_prof()`, `ice_rem_prof()`, `ice_add_prof_id_flow()`, `ice_rem_prof_id_flow()`, `ice_flow_assoc_fdir_prof()`, and `ice_search_prof_id()`.

## Integration Points

RSS control paths call `ice_add_rss_cfg()`, `ice_rem_rss_cfg()`, `ice_add_avf_rss_cfg()`, `ice_set_rss_cfg_symm()`, and `ice_get_rss_cfg()` to manage hash input sets per VSI.

Flow Director/raw parser paths call `ice_flow_set_parser_prof()` to program a parser-derived field vector directly and associate it with destination and control VSIs.

Reset/replay paths use `ice_replay_rss_cfg()` and `ice_rem_vsi_rss_cfg()` to preserve or clean up per-VSI RSS behavior.

## Risks

Header-to-PTYPE filtering is complex and order-sensitive. Adding a new protocol header or PTYPE class requires updating both the enum/macro vocabulary and `ice_flow_proc_seg_hdrs()`.

Extraction sequence creation can fail due to limited field-vector words. Sibling fields such as TTL/protocol and ICMP type/code share extraction entries, so mask handling must stay consistent.

RSS symmetry depends on detecting paired source/destination fields. Invalid hash field combinations are skipped or rejected, and raw parser profiles need bounds checks when pairing field-vector entries.

`ICE_FLOW_ENTRY_HNDL()` exposes software pointers as handles. Stale or invalid handles can only be guarded by caller discipline and the explicit invalid-handle check.

Locking crosses `hw->fl_profs_locks[blk]`, `prof->entries_lock`, and `hw->rss_locks`. The established flows should be preserved when adding call paths.

## Test and Build Signals

Build coverage should catch enum/table drift, especially the `static_assert(ICE_FLOW_FIELD_IDX_MAX <= 64)` in the header and uses of field indices in bitmaps.

Runtime tests should cover RSS add/remove for IPv4, IPv6, TCP, UDP, SCTP, tunneled inner/outer headers, GTP/PFCP/L2TP/ESP/AH cases, symmetric RSS toggling, AVF RSS bitmap translation, reset replay, and Flow Director parser profile association.

Important failure signals are `-EINVAL` for invalid segment/header combinations, `-ENOSPC` for extraction sequence or profile exhaustion, `-ENOENT` for missing profiles, and `-EIO` for unsupported or inconsistent RSS requests.
