# Research: sources/linux/fs/xfs/xfs_buf.h

## Purpose
`xfs_buf.h` defines the XFS metadata buffer cache ABI: buffer flags, buffer target state, buffer map records, verifier callbacks, `struct xfs_buf`, and public buffer lifecycle/I/O helpers.

## Important APIs/Data Structures
- Buffer flags include read/write state, async, done, stale, write failure, log recovery, kmem backing, delayed-write queue, livescan, incore lookup, and trylock behavior.
- `struct xfs_buftarg` represents a block-device or memory-backed buffer target with sector geometry, DAX device, hash table, LRU, shrinker, readahead counter, rate limiter, and atomic-write limits.
- `struct xfs_buf_map` describes disk address and length for one mapped segment.
- `struct xfs_buf_ops` provides metadata magic values and read/write/structure verifier callbacks.
- `struct xfs_buf` stores cache key, length, locks, references, LRU/list links, target, backing address, map array, transaction/log item links, pin count, I/O error state, retry state, verifier ops, and RCU head.
- Inline helpers wrap common single-map buffer get/read/readahead calls and provide offset, zeroing, checksum, daddr, one-shot, and pinned checks.

## Control Flow
The header exposes the expected lifecycle: get or read a locked buffer, use or modify `b_addr`, attach verifiers and transaction state as needed, submit writes or queue delayed writes, then unlock and release. Inline wrappers construct single-entry maps and call the mapped APIs in `xfs_buf.c`.

## Dependencies
It depends on Linux list, spinlock, mm, fs, DAX, uio, list_lru, lockref, XFS checksum helpers, and XFS core types such as `xfs_daddr_t`, `xfs_mount`, and `xfs_failaddr_t`.

## Integration Points
All metadata readers/writers include this header to interact with the buffer cache. Verifier implementations plug into `xfs_buf_ops`, transaction code attaches log items to buffers, and mount code creates/configures buftargs.

## Risks
Several fields have strict locking expectations: `b_lockref`, `b_sema`, `b_lru`, `b_pin_count`, and delayed-write list state must be manipulated through the proper helpers. `xfs_buf_offset` and `xfs_buf_zero` assume a contiguous virtual `b_addr`, which is provided by the buffer allocation layer. Buffer flag misuse can trigger stale data, lost writes, or leaked references.

## Test/Build Signals
Build coverage should include normal block-device, DAX, memory-backed buffer, and shrinker configurations. Runtime tests should exercise public wrappers, checksum helpers, verifier callbacks, delayed-write queue APIs, LRU one-shot behavior, and buffer target setup/teardown.
