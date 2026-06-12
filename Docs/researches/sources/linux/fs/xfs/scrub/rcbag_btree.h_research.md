# Research: sources/linux/fs/xfs/scrub/rcbag_btree.h

## Purpose
This header defines the on-memory-block format and exported helpers for the rcbag in-memory btree.

## Important APIs/Data Structures
`RCBAG_MAGIC` identifies rcbag btree blocks. `struct rcbag_key` keys records by AG startblock and blockcount. `struct rcbag_rec` adds a 64-bit refcount. `rcbag_ptr_t` is the btree pointer type. Address macros compute record, key, and pointer locations in a btree block. The header declares max-record/size helpers, cursor cache lifecycle, memory cursor/init, and lookup/get/update/insert operations.

## Control Flow
There is no runtime control flow except conditional compilation. With `CONFIG_XFS_BTREE_IN_MEM`, full declarations are available; otherwise cursor cache init/destroy become no-op macros.

## Dependencies
The header depends on XFS in-memory btree support and generic XFS btree types. It assumes reflink/refcount scrub support only on CRC-enabled filesystems by using `XFS_BTREE_LBLOCK_CRC_LEN`.

## Integration Points
`rcbag.c` includes this header to implement the refcount bag. Some address macros are noted as used by userspace even if not visible in this subset.

## Risks
The key lacks owner identity; callers must only insert records into a context where startblock/blockcount are sufficient to identify bag entries. Conditional compilation can hide APIs if in-memory btrees are unavailable.

## Test/Build Signals
Compile signals include struct size compatibility with generic btree unions and successful builds in both `CONFIG_XFS_BTREE_IN_MEM` states. Runtime signals come from `rcbag_btree.c` verifiers.
