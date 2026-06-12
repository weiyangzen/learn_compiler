# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_atcam.c

## Purpose
This file implements the algorithmic TCAM (A-TCAM) frontend used by Spectrum ACL TCAM ops. It chooses region types by key size, manages large-key IDs for 12KB regions, programs A-TCAM entries through `PTCE3`, tracks duplicate encoded entries, updates ERP/Bloom-filter state, and spills rules into C-TCAM when A-TCAM insertion is not possible.

## Important APIs/Data Structures
`struct mlxsw_sp_acl_atcam_lkey_id` represents a large-key ID with a hash key made from encoded MSB key blocks and an ERP ID. `struct mlxsw_sp_acl_atcam_region_ops` abstracts generic and 12KB region behavior. Generic regions use a single dummy lkey ID, while 12KB regions use `struct mlxsw_sp_acl_atcam_region_12kb` with a rhashtable and bitmap of hardware large-key IDs.

Public APIs include `mlxsw_sp_acl_atcam_region_associate`, `mlxsw_sp_acl_atcam_region_init`, `mlxsw_sp_acl_atcam_region_fini`, chunk init/fini, entry add/delete/action replace, A-TCAM global init/fini, and rehash hint wrappers.

## Control Flow
Region init stores the parent TCAM region and A-TCAM core, determines region type from AFK key block count, initializes the A-TCAM entry hash, initializes region-type private state, initializes ERP state, and initializes the embedded C-TCAM region for spillover.

Entry add encodes rule key and mask with AFK, obtains an ERP mask, computes optional delta metadata, clears delta bits from the encoded key, adds the entry to the A-TCAM list, inserts it into the duplicate-detection hash, updates the Bloom filter through ERP, and writes the `PTCE3` hardware entry. If A-TCAM insertion fails, it traces a spill and tries `mlxsw_sp_acl_ctcam_entry_add` with C-TCAM priority fill. Delete and action replacement dispatch to either A-TCAM or embedded C-TCAM based on whether the ERP mask marks the entry as C-TCAM.

## Dependencies
The file depends on AFK key encoding, TCAM region structures, ERP mask/delta/Bloom-filter APIs, C-TCAM APIs, Spectrum core resources such as `ACL_MAX_LARGE_KEY_ID` and `ACL_MAX_REGIONS`, rhashtable, refcount, bitmap helpers, tracepoints, and register writers for `PERAR` and `PTCE3`.

## Integration Points
`spectrum_acl_tcam.c` creates A-TCAM regions through hardware-specific TCAM ops. `spectrum_acl_erp.c` owns ERP tables and rehash hints. `spectrum_acl_bloom_filter.c` updates Bloom filters. `spectrum_acl_ctcam.c` is the fallback path used for duplicate keys, exceeded masks, or otherwise unfit A-TCAM rules.

## Risks
A-TCAM cannot store identical encoded key plus ERP ID entries, so duplicate detection must be correct to avoid invalid hardware state. Bloom filter updates must happen before hardware insertion and be rolled back on failure. Large-key ID sharing for 12KB regions depends on clearing the correct key blocks before hashing. The region association assumes every region has 12 key blocks and maps `region_id * 3` to hardware regions, so resource sizing must match that assumption.

## Test/Build Signals
Build signals are successful compilation with ERP, Bloom filter, C-TCAM, AFK, and register declarations. Runtime signals include successful region association, correct spill traces when A-TCAM cannot accept a rule, balanced lkey ID refcounts, no leftover `entries_list` entries on region fini, and successful action update through either `PTCE3` or C-TCAM.
