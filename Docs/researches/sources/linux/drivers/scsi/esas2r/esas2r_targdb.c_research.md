# Research: sources/linux/drivers/scsi/esas2r/esas2r_targdb.c

## Purpose

`esas2r_targdb.c` manages the ESAS2R in-memory target database. It initializes target slots, adds RAID and pass-through targets discovered by firmware, removes targets, reports target state changes to the SCSI hotplug path, and provides lookup/count helpers by SAS address, identifier, virtual ID, and next-present target ID.

## Important APIs and Data Structures

Public APIs are `esas2r_targ_db_initialize`, `esas2r_targ_db_remove_all`, `esas2r_targ_db_report_changes`, `esas2r_targ_db_add_raid`, `esas2r_targ_db_add_pthru`, `esas2r_targ_db_remove`, `esas2r_targ_db_find_by_sas_addr`, `esas2r_targ_db_find_by_ident`, `esas2r_targ_db_find_next_present`, `esas2r_targ_db_find_by_virt_id`, and `esas2r_targ_db_get_tgt_cnt`.

The file operates on `struct esas2r_adapter` fields `targetdb`, `targetdb_end`, `mem_lock`, and `flags`. Each `struct esas2r_target` carries state fields (`target_state`, `buffered_target_state`, `new_target_state`), mapping fields (`virt_targ_id`, `phys_targ_id`), RAID geometry (`block_size`, `inter_byte`, `inter_block`), identity (`identifier`, `identifier_len`, `sas_addr`), and flags such as `TF_USED` and `TF_PASS_THRU`.

## Control Flow

Initialization clears every target slot and marks it not present with no pending state. `esas2r_targ_db_remove_all` walks present targets, removes each under `mem_lock`, and optionally notifies the higher-level state-change path.

`esas2r_targ_db_report_changes` skips work while discovery is pending. Otherwise it compares each target's buffered state with its current state under `mem_lock`, updates the buffered state when changed, and calls `esas2r_target_state_changed` for visible transitions.

RAID target addition uses the discovery context virtual ID as the target-table index, validates the ID and RAID dimensions, fills RAID geometry, clears pass-through mode, and marks the target present. Pass-through addition first tries to reuse an existing target with the same identifier; otherwise it uses the discovery virtual ID, validates identifier length and state, records virtual/physical IDs and identifier bytes, marks pass-through mode, and marks the target present.

Lookup helpers perform linear scans over the target table. `esas2r_targ_db_find_next_present` returns the next target ID greater than the supplied one, or `ESAS2R_MAX_TARGETS` if none is found.

## Dependencies

The file includes `esas2r.h` and depends on adapter/target/discovery structures, target-state constants (`TS_PRESENT`, `TS_NOT_PRESENT`, `TS_INVALID`, `TS_LUN_CHANGE`), target flags, `ESAS2R_MAX_TARGETS`, `ESAS2R_TARG_ID_INV`, spinlocks, and trace/debug macros.

The only cross-file call visible here is `esas2r_target_state_changed`, implemented in `esas2r_main.c`, which queues SCSI add/remove/lun-change work.

## Integration Points

Discovery code populates this database through the add/remove APIs. Ioctl paths use lookups by SAS address, target ID, and next-present target to service CSMI and HBA device-address requests. SCSI hotplug integration happens through `esas2r_targ_db_report_changes` and `esas2r_target_state_changed`.

The database is also read by proc display code in `esas2r_main.c`, which reports buffered present targets to users.

## Risks

Most lookup helpers do not take `mem_lock` themselves. Callers must provide locking when concurrent discovery, ioctl, or hotplug work can mutate target state.

Pass-through target reuse by identifier can preserve an older table slot while updating virtual and physical IDs. That behavior is intentional for stable identity but can surprise code expecting discovery virtual ID to equal table index.

RAID target addition rejects zero block size or interleave, but it does not validate divisibility beyond computing `interleave / block_size`. Bad firmware discovery data could produce unexpected geometry.

`find_next_present` returns an out-of-range sentinel rather than a nullable pointer, so callers must treat `ESAS2R_MAX_TARGETS` as no-more-targets.

## Test and Build Signals

Build signals include valid target/discovery structure fields and no missing state or flag constants.

Runtime validation should cover initial empty target tables, RAID add with valid and invalid geometry, pass-through add and reuse by identifier, remove-all with and without notification, state-change reporting while discovery is idle versus pending, SAS address lookup, virtual ID lookup, next-present iteration, and target count under `mem_lock`.
