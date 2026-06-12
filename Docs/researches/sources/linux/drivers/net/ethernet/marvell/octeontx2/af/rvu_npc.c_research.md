# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.c

## Purpose

`rvu_npc.c` is the core Admin Function implementation for the Marvell OcteonTX2/CN10K/CN20K NPC block. It initializes NPC parser hardware, loads KPU and MCAM key extraction profiles, manages MCAM entries and counters, installs default packet steering rules, and serves mailbox requests for raw MCAM allocation, programming, statistics, parse mode, and KEX configuration.

The file sits below higher-level network control paths and exposes the primitive operations used by flow steering, default unicast/broadcast/promiscuous/allmulti rules, RSS action updates, exact-match drop rules, and CN20K-specific MCAM index handling.

## Important APIs and Data Structures

- Interface helpers: `is_npc_intf_tx()`, `is_npc_intf_rx()`, and `is_npc_interface_valid()` classify NPC interfaces and validate them against `rvu->hw->npc_intfs`.
- PKIND and parser APIs: `rvu_npc_set_pkind()`, `rvu_npc_get_pkind()`, `npc_config_ts_kpuaction()`, `npc_load_kpu_profile()`, `npc_config_kpuaction()`, and `npc_enable_mask()` program parser entry behavior and optional timestamp pointer adjustment.
- MCAM addressing APIs: `npc_get_nixlf_mcam_index()`, `npc_get_bank()`, `is_mcam_entry_enabled()`, `npc_enable_mcam_entry()`, `npc_read_mcam_entry()`, `npc_get_mcam_action()`, and `npc_set_mcam_action()` translate logical entries to hardware banks/registers.
- Default steering APIs: `rvu_npc_install_ucast_entry()`, `rvu_npc_install_promisc_entry()`, `rvu_npc_install_bcast_match_entry()`, `rvu_npc_install_allmulti_entry()`, and matching enable/disable helpers create reserved NIXLF/PF rules.
- Resource lifecycle APIs: `rvu_npc_init()`, `rvu_npc_freemem()`, `npc_mcam_rsrcs_init()`, and `npc_mcam_rsrcs_deinit()` allocate bitmaps, maps, counters, reserved entries, and parser state.
- Mailbox handlers: `rvu_mbox_handler_npc_mcam_alloc_entry()`, `*_free_entry()`, `*_read_entry()`, `*_write_entry()`, `*_ena_entry()`, `*_dis_entry()`, `*_shift_entry()`, counter handlers, `*_alloc_and_write_entry()`, `*_get_kex_cfg()`, `*_set_pkind()`, `*_read_base_steer_rule()`, and `*_mcam_entry_stats()` are the external AF service surface.
- Key structures are mostly defined in included headers: `struct rvu`, `struct rvu_hwinfo`, `struct npc_mcam`, `struct npc_pkind`, `struct mcam_entry`, `struct rvu_npc_mcam_rule`, `struct npc_mcam_alloc_entry_req/rsp`, and NIX action bitfield structs.

## Control Flow

Initialization starts in `rvu_npc_init()`. It locates the NPC block, reads hardware constants in `rvu_npc_hw_init()`, disables all MCAM entries, allocates PKIND resources, configures either CN20K or legacy parser profiles, writes layer defaults and packet checker settings, configures miss actions through `rvu_npc_setup_interfaces()`, programs hash secrets, loads the MKEX profile, initializes MCAM software resources, scans flow steering support through `npc_flow_steering_init()`, and then performs CN20K-specific init when needed.

KPU/MKEX profile loading uses a fallback chain. `npc_load_kpu_profile()` starts from the built-in default, attempts a named firmware file, falls back to firmware database profile mapping via `npc_fwdb_prfl_img_map()`, validates custom profile signatures/versions/sizes in `npc_apply_custom_kpu()`, and reverts to defaults on failure. MKEX loading similarly maps firmware database records by profile name and then calls `npc_program_mkex_profile()`.

MCAM programming converts logical `struct mcam_entry` words into hardware CAM0/CAM1 values with `npc_get_keyword()` and `npc_config_mcam_entry()`. Entries are disabled and cleared before rewrite, written across one or more banks depending on key size, then action/tag action registers are updated and the entry is re-enabled if requested. CN20K paths delegate hardware details to `npc_cn20k_*` helpers.

Allocation is bitmap-based for legacy silicon. `npc_mcam_alloc_entries()` divides entries into high-priority, middle, and low-priority zones, supports contiguous and non-contiguous allocation, honors relative priority requests, uses a reverse bitmap for low-priority/reverse search, and records owner mappings. CN20K allocation uses virtual/real index helpers and key-width-aware allocation before updating the common maps.

Default traffic rules are installed through `npc_install_flow()` in `rvu_npc_fs.c` by building `npc_install_flow_req` instances here. Unicast rules match DMAC and channel, broadcast and allmulti can use multicast replication if hardware supports it, and promiscuous/allmulti entries try to inherit RSS action from the default unicast rule.

## Dependencies

This file depends on kernel bitfield, module, PCI, firmware, memory allocation, bitmap, mutex, and list primitives through included driver headers. Register access is through `rvu_read64()` and `rvu_write64()` plus register macros from `rvu_reg.h`, `rvu_struct.h`, `cn20k/reg.h`, and NPC-specific headers.

It calls into NIX and RVU helpers for LF ownership, PF/VF decoding, multicast lists, RSS contexts, channels, representor mode, and capability flags. It depends on `rvu_npc_fs.c` for `rvu_mbox_handler_npc_install_flow()`, `npc_flow_steering_init()`, `npc_mcam_enable_flows()`, and `npc_mcam_disable_flows()`. It also depends on `rvu_npc_hash.c` for secret keys and hash MKEX programming.

CN20K support is integrated through `cn20k/npc.h` and related helpers such as `npc_cn20k_parser_profile_init()`, `npc_cn20k_load_mkex_profile()`, `npc_cn20k_init()`, virtual index conversion, and extended MCAM read/write/enable paths.

## Integration Points

- AF mailbox dispatch calls the `rvu_mbox_handler_*` functions to allocate, program, shift, enable, disable, inspect, and count MCAM entries and counters.
- NIX setup/teardown code calls default-rule installers, `rvu_npc_update_flowkey_alg_idx()`, `rvu_npc_enable_default_entries()`, `rvu_npc_disable_default_entries()`, `rvu_npc_disable_mcam_entries()`, and `rvu_npc_free_mcam_entries()`.
- CGX/LMAC configuration uses PKIND, custom parse mode, and timestamp KPU action configuration.
- Flow steering uses the low-level MCAM read/write/action/resource helpers and the `mcam->mcam_rules` list maintained here and in `rvu_npc_fs.c`.
- Exact-match MAC filtering reserves MCAM drop rules through `npc_mcam_rsrcs_reserve()`, `npc_install_mcam_drop_rule()`, and `rvu_npc_enable_mcam_by_entry_index()`.

## Risks

- MCAM resource state spans bitmaps, reverse bitmaps, entry-to-owner maps, counter maps, action registers, and rule lists. Any missed update can leak entries, reuse active entries, or return stale stats.
- Some helper comments require `mcam->lock` to be held, but not every caller visibly locks locally. Callers must preserve lock discipline around `npc_mcam_set_bit()`, `npc_mcam_clear_bit()`, entry maps, and counter maps.
- CN20K virtual index conversion is mixed into common handlers. Forgetting `npc_cn20k_vidx2idx()` or using a legacy register path on CN20K can corrupt the wrong entry.
- Default PF/VF rules have special ownership and action fixups. Changes around `npc_fixup_vf_rule()`, default-rule owner relaxation, or VF initialization gating can alter packet delivery for VFs.
- KPU/MKEX profile parsing trusts binary layout after signature/version checks. Size, alignment, and firmware database offset handling are sensitive to profile format changes.
- The code writes hardware registers directly and often returns driver-specific mailbox error codes. Error paths must keep software bitmaps, counters, and hardware state consistent.

## Test and Build Signals

- Build coverage should include this driver with `CONFIG_OCTEONTX2_AF` and platforms that compile CN20K paths.
- Useful warning signals include format/bitfield truncation warnings, sparse endian warnings around `__force u16`, and missing prototype warnings for mailbox handlers.
- Functional validation should exercise NPC init, firmware profile fallback, MCAM allocation/free, contiguous/non-contiguous priority allocation, entry write/read/shift, counter allocation/stat reads, default unicast/promisc/broadcast/allmulti rules, RSS algorithm updates, and teardown.
- Hardware or emulator tests should cover both legacy and CN20K paths because bank arithmetic, key size, per-entry counters, and register layouts differ substantially.
