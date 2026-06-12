# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_erp.c

## Purpose
This file manages ERP, extended region parameters, for A-TCAM regions. It aggregates ACL masks with `objagg`, programs master masks and ERP tables, manages ERP IDs and table slots, handles A-TCAM/C-TCAM/delta transitions, updates Bloom filters, and supplies rehash hints that can reduce ERP root count.

## Important APIs/Data Structures
`struct mlxsw_sp_acl_erp_core` owns global ERP table allocation state, hardware entry sizes, the Bloom filter, and ERP bank count. `struct mlxsw_sp_acl_erp_key` contains an encoded mask plus a `ctcam` marker. `struct mlxsw_sp_acl_erp` represents an ERP root with ID, table index, mask bitmap, list membership, and owning table. `struct mlxsw_sp_acl_erp_table` holds master-mask counts, ERP ID/index bitmaps, A-TCAM ERP list, counters for A-TCAM/C-TCAM/deltas, `objagg`, and locks.

Public APIs include `mlxsw_sp_acl_erp_mask_get/put`, mask predicates and ID helpers, delta accessors/clear/value helpers, Bloom insert/remove wrappers, rehash hint get/put, per-region init/fini, and global ERP init/fini.

## Control Flow
Global init allocates ERP core state, queries ERP bank resources, creates a gen_pool for hardware ERP table rows, initializes the Bloom filter, and records per-region-type ERP entry sizes. Region init creates an `objagg` table, initializes the hardware master mask to zero through `PERCR`, and disables ERP-table lookup through `PERERP`.

Mask acquisition builds an ERP key and asks `objagg` for an object. Root creation uses a state machine: no mask uses only a master mask; a second A-TCAM mask transitions to an ERP table; more masks expand the ERP table; C-TCAM masks and deltas force ERP-table use; teardown can transition back to a master mask or unused state. ERP table programming uses `PERPT` and `PERERP`, while master mask updates use `PERCR`. Bloom updates are skipped when the table is not in use, otherwise they target the ERP bank derived from the root index.

Delta handling accepts only differences of up to eight consecutive bits where the child mask adds bits relative to the parent. Deltas clear variable bits from the encoded key and store the extracted value in the A-TCAM entry.

## Dependencies
The file depends on Linux bitmap, genalloc, objagg, mutex, list, rtnetlink context, Spectrum resources, A-TCAM region structures, Bloom filter APIs, and register packers for `PERCR`, `PERPT`, and `PERERP`.

## Integration Points
A-TCAM calls ERP APIs while inserting or deleting entries and when computing delta metadata. TCAM rehash asks for ERP rehash hints and uses them to recreate regions. Bloom filter updates are routed through ERP so they follow ERP-table state. The region type supplied by A-TCAM controls hardware ERP entry sizing.

## Risks
The ERP state machine is subtle: incorrect transitions can leave hardware using the wrong master mask or ERP table. Gen-pool allocation uses an offset because zero means allocation failure. Rollbacks around table expansion, transition, master-mask updates, and Bloom updates must stay balanced. Delta bit calculations use reversed mask indexing and must match encoded-key layout exactly. The hard limit of 16 ERPs per region can force spills or allocation failures.

## Test/Build Signals
Build signals include successful compilation with `objagg`, genalloc, Bloom filter, A-TCAM, and register helpers. Runtime signals include successful ERP resource queries, correct transitions between no-mask/master-mask/ERP-table modes, no leaked ERP IDs or table allocations at region fini, rehash hints returning `-EAGAIN` when no improvement is expected, and stable A-TCAM lookup behavior after mask aggregation and deltas.
