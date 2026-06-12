# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ddp.c

## Purpose

`ice_ddp.c` implements Dynamic Device Personalization package handling for the ICE driver. It validates DDP package files, enumerates package sections and entries, extracts metadata and hints, downloads signed or unsigned package buffers to firmware, initializes switch profile and packet type tables, exposes package buffer builders for runtime updates, and applies optional runtime Tx scheduler topology configuration.

## Important APIs and Data Structures

- Public initialization/update APIs: `ice_init_pkg()`, `ice_copy_and_init_pkg()`, `ice_free_seg()`, `ice_is_init_pkg_successful()`, `ice_update_pkg()`, `ice_update_pkg_no_lock()`, `ice_aq_upload_section()`, and `ice_cfg_tx_topo()`.
- Public enumeration/builder APIs: `ice_pkg_enum_section()`, `ice_pkg_enum_entry()`, `ice_pkg_buf_alloc()`, `ice_pkg_buf_free()`, `ice_pkg_buf_reserve_section()`, `ice_pkg_buf_alloc_section()`, `ice_pkg_buf_alloc_single_section()`, `ice_pkg_buf_get_active_sections()`, and `ice_pkg_buf()`.
- Profile APIs: `ice_get_sw_fv_bitmap()`, `ice_get_sw_fv_list()`, and `ice_init_prof_result_bm()`.
- Key structures from `ice_ddp.h`: package/segment headers, `struct ice_seg`, `struct ice_buf_hdr`, `struct ice_pkg_enum`, `struct ice_fv`, boost TCAM entries, label sections, signing segments, and runtime config segments.
- Internal send state is tracked by `struct ice_ddp_send_ctx`, which controls delayed "last buffer" marking for Admin Queue package downloads.

## Control Flow

`ice_init_pkg()` is the main entry. It verifies the package header and segment bounds, extracts metadata and required signing information, checks that a matching device segment and signing segment exist when required, validates package version against driver and NVM package info, scans labels for tunnel and double-VLAN hints, downloads the package, queries active package information, maps already-loaded states to specific DDP states, and on success stores `hw->seg`, initializes package-related registers, fills block tables, packet type bitmap, and max switch profile index.

Package download chooses signed or unsigned paths. Unsigned packages find the buffer table in the ICE segment and stream non-metadata buffers under the global config lock. Signed packages acquire the same global lock, find matching signing segments for the device segment/signature type, download signature buffers plus referenced config buffer ranges, and finish with a last-buffer AQ command when indicated by signing segment flags. `ice_ddp_send_hunk()` delays sending the previous hunk until the next hunk is known so it can set the final flag correctly.

Section enumeration begins with `ice_pkg_enum_section()` and can be lifted to entry enumeration with `ice_pkg_enum_entry()` plus a section-specific handler. This powers field-vector scans, label scans, marker PTYPE scans, and boost TCAM lookup.

Runtime package updates use `ice_update_pkg()` to acquire the change lock and call `ice_update_pkg_no_lock()`, which sends each buffer through the AQ update package command with the last flag on the final buffer.

`ice_cfg_tx_topo()` checks firmware topology compatibility, reads current topology flags, avoids reapplying existing topology, validates the runtime config segment and 5-layer topology section from the package, acquires the global config lock, sets topology through AQ, triggers a core reset to clear/apply topology state, and reinitializes hardware.

## Dependencies

- Includes `ice_common.h`, `ice.h`, `ice_ddp.h`, and `ice_sched.h`.
- Uses Admin Queue command helpers, resource locks (`ice_acquire_res`, `ice_release_res`, change lock helpers), VLAN mode setup, reset and hardware init/deinit helpers, scheduler constants, and package table-fill helpers.
- Uses Linux bitmap/list APIs, device-managed memory allocation, endian conversion, `kzalloc` cleanup attributes, and firmware AQ status codes.

## Integration Points

- Driver probe/firmware loading code calls `ice_copy_and_init_pkg()` or `ice_init_pkg()` to activate DDP package contents before switch/flow features are configured.
- Switch recipe and flow code uses field-vector bitmaps/lists and profile result bitmaps initialized from package sections.
- Tunnel and VLAN mode code consumes hints cached from package label and boost TCAM sections.
- Runtime topology setup can force hardware reset and reinitialization, affecting the broader probe/init sequence.
- Runtime package update helpers are used by feature code that builds package sections dynamically.

## Risks

- Package validation is security- and stability-sensitive; every segment, section, offset, and size check protects later pointer arithmetic into firmware-supplied or file-supplied data.
- Global config lock handling coordinates multiple PFs. Already-loaded, lock-failure, and reset-in-progress paths must not be treated as ordinary success without checking state.
- Signed package handling depends on matching segment IDs and signature types by MAC type; wrong mapping can reject valid packages or attempt unsupported loads.
- `ice_cfg_tx_topo()` triggers core reset and hardware reinitialization; failures can leave the device unavailable to the caller.
- Enumeration handlers must match section type and count bounds; a bad handler or wrong section ID can produce invalid profile data.

## Test and Build Signals

- Build requires DDP struct definitions, AQ opcodes, scheduler constants, and block/table helpers from the ICE driver.
- Runtime signals include package version/name logs, DDP state return value, active package info, populated `hw->seg`, initialized `hw_ptype`, tunnel/DVM hints, and max profile index.
- Tests should cover invalid package length/format, unsupported version, missing metadata/segment/signature, already-loaded package state, AQ download error mapping, package section enumeration, dynamic section building, and Tx topology apply/reapply/error paths.
