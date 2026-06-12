# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_bloom_filter.c

## Purpose
This file implements Bloom filter indexing and reference-counted programming for A-TCAM ERP lookups. It supports Spectrum-2/3 and Spectrum-4 key layouts, computes hardware Bloom filter indices from encoded ACL keys, ERP IDs, and region IDs, and programs `PEABFE` records when a Bloom bit transitions between unused and used.

## Important APIs/Data Structures
`struct mlxsw_sp_acl_bf` stores a mutex, per-bank Bloom filter size, and a flexible array of refcounts indexed by ERP bank and Bloom index. `struct mlxsw_sp_acl_bf_ops` supplies the device-generation-specific `index_get` callback.

Important functions are `mlxsw_sp_acl_bf_entry_add`, `mlxsw_sp_acl_bf_entry_del`, `mlxsw_sp_acl_bf_init`, `mlxsw_sp_acl_bf_fini`, and the generation-specific ops tables `mlxsw_sp2_acl_bf_ops` and `mlxsw_sp4_acl_bf_ops`. Internal helpers encode Bloom keys and compute CRC-16 for Spectrum-2/3 or CRC-10 plus CRC-6 for Spectrum-4.

## Control Flow
Bloom entry add locks the filter, computes the generation-specific Bloom index, maps ERP bank plus index to a refcount slot, and if the slot is already nonzero only increments the refcount. If the slot is zero, it writes an enable record to `PEABFE`, then sets the refcount to one. Delete performs the inverse: it decrements under lock and writes a disable record only when the refcount reaches zero.

Bloom key encoding copies up to three chunks of four 36-bit AFK key blocks, combines ERP ID and region ID, and applies generation-specific padding and chunk shifting. Spectrum-4 has no padding and shifts chunks to compensate for two unused bits between ID and key fields.

## Dependencies
The file depends on `spectrum.h` and `spectrum_acl_tcam.h` for device state, A-TCAM region/entry structures, AFK key-info block counts, and register constants. It uses Linux mutexes, refcounts, memory allocation, endian conversion, and `PEABFE` register packing/writes.

## Integration Points
ERP calls `mlxsw_sp_acl_bf_entry_add` and `mlxsw_sp_acl_bf_entry_del` when an ERP table is in use. A-TCAM entry insertion updates the Bloom filter before writing A-TCAM hardware entries. Device-specific ACL initialization chooses either Spectrum-2 or Spectrum-4 Bloom filter ops through `mlxsw_sp->acl_bf_ops`.

## Risks
The key layout is bit-position sensitive. Incorrect chunk offsets, padding, or Spectrum-4 shifting would create Bloom false negatives and break A-TCAM lookup. Refcount underflow or missed delete writes can leave stale hardware Bloom bits. The add path allocates the register payload while holding the mutex, so allocation failure must be handled without corrupting refcounts.

## Test/Build Signals
Build signals include successful references to generation-specific ops and `PEABFE` packers. Runtime signals include stable add/delete behavior under shared Bloom indices, no stale Bloom bits after rule deletion, correct behavior for 2KB/4KB/8KB/12KB key sizes, and successful A-TCAM lookups on both Spectrum-2/3 and Spectrum-4 hardware families.
