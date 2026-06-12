# Research: sources/linux/fs/btrfs/orphan.h

## Purpose
This header declares the Btrfs orphan item insertion and deletion helpers implemented by `orphan.c`. It exposes a small transaction-scoped API for maintaining orphan records in a Btrfs root.

## Important APIs/Data Structures
- Forward declarations name `struct btrfs_trans_handle` and `struct btrfs_root`.
- `btrfs_insert_orphan_item()` inserts a zero-sized orphan item for a caller-provided offset.
- `btrfs_del_orphan_item()` removes the matching orphan item or returns `-ENOENT` if it is not present.

## Control Flow
Callers include this header when they need to record or clear orphan work inside an existing transaction. The caller passes the transaction, target root, and offset; the implementation constructs the fixed orphan key and performs the btree operation.

## Dependencies
The header only includes `<linux/types.h>` for `u64` and uses forward declarations to avoid importing full Btrfs tree and transaction definitions.

## Integration Points
- Orphan cleanup and mutation paths use this header to update orphan btree items without depending on implementation details.
- `orphan.c` provides the backing definitions.
- Transaction and root ownership stay external, so this interface fits into broader operations that already reserve metadata and hold transaction context.

## Risks
- The API does not document transaction reservation requirements; misuse can surface as btree insertion/deletion failures.
- The meaning of `offset` is controlled by higher-level orphan users, so inconsistent offset conventions would make cleanup unreliable.
- There is no lookup-only helper; callers needing existence checks must use delete semantics or lower-level tree search.

## Test/Build Signals
- Header/implementation prototype matching is verified by normal builds.
- Tests should cover callers that create and remove orphan items around unlink/truncate/recovery workflows.
- Negative tests should validate absent item deletion returns `-ENOENT` and allocation/tree errors propagate.
