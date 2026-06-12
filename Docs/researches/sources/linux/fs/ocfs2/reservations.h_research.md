# Research: sources/linux/fs/ocfs2/reservations.h

## Purpose
`reservations.h` declares OCFS2 allocation reservation structures, constants, flags, and public functions. It is the interface used by allocation code to create, type, restart, discard, consume, and query reservation windows over a disk bitmap.

## Important APIs/Data Structures
- `OCFS2_DEFAULT_RESV_LEVEL`, `OCFS2_MAX_RESV_LEVEL`, and `OCFS2_MIN_RESV_LEVEL`: reservation sizing policy bounds.
- `struct ocfs2_alloc_reservation`: one reservation window with rbtree linkage, current range, most recent allocation range, LRU linkage, and flags.
- `OCFS2_RESV_FLAG_INUSE`: marks membership in a reservation rbtree.
- `OCFS2_RESV_FLAG_TMP`: temporary reservation, intended for immediate use.
- `OCFS2_RESV_FLAG_DIR`: reservation for an unindexed directory btree.
- `struct ocfs2_reservation_map`: reservation rbtree, current disk bitmap pointer, superblock pointer, bitmap length, and LRU list.
- `OCFS2_RESV_TYPES`: valid public type flags for `ocfs2_resv_set_type()`.
- Public functions include initialization, type setting, directory allowance checking, discard, map restart/uninit, reservation lookup, and claimed-bit reporting.

## Control Flow
Callers initialize an `ocfs2_alloc_reservation` once, optionally set type flags, and initialize an `ocfs2_reservation_map` for a bitmap. Whenever the backing bitmap changes, callers restart the map with a bit count and disk bitmap pointer, which discards existing windows.

Allocation callers ask `ocfs2_resmap_resv_bits()` to populate a candidate start and length from the reservation. After actual bitmap allocation, they call `ocfs2_resmap_claimed_bits()` with the claimed range so the reservation can advance or be discarded. If the caller no longer wants a reservation, it calls `ocfs2_resv_discard()`.

## Dependencies
The header depends on Linux rbtree definitions and OCFS2 core types, especially `struct ocfs2_super`. It does not include implementation details for bitmap scanning or locking; those are in `reservations.c`.

## Integration Points
- Included by allocator code that stores `ocfs2_alloc_reservation` per inode or per allocation context.
- Directory allocation code can query `ocfs2_dir_resv_allowed()` before using directory-specific reservation windows.
- Local alloc or bitmap refresh paths can call `ocfs2_resmap_restart()` when the valid bitmap range changes.

## Risks
- The API requires disciplined caller sequencing: reserve, allocate, then report claimed bits.
- `m_disk_bitmap` is a raw pointer owned elsewhere; callers must ensure it remains valid for reservation operations.
- The meaning of flags is partly internal (`INUSE`) and partly public (`TMP`, `DIR`), so callers must not mutate `INUSE` directly.

## Test/Build Signals
- Build signals are mostly signature compatibility with allocation callers and rbtree/list fields.
- Tests should verify that reservation objects initialized by this API can be reused across discard and restart, and that type flags are accepted only within `OCFS2_RESV_TYPES`.
