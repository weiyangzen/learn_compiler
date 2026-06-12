# Research: sources/linux/fs/ceph/io.c

## Purpose
- Provides CephFS data-path coordination helpers that serialize buffered I/O and direct I/O transitions on a per-inode basis.
- Maintains the `CEPH_I_ODIRECT` flag so active readers/writers know whether buffered cache paths or direct paths must be blocked and drained.

## Important APIs/Data Structures
- Public APIs are `ceph_start_io_read`, `ceph_end_io_read`, `ceph_start_io_write`, `ceph_end_io_write`, `ceph_start_io_direct`, and `ceph_end_io_direct`.
- Internal helpers are `ceph_block_o_direct` and `ceph_block_buffered`.
- Key state is `struct inode`, `struct ceph_inode_info`, `inode->i_rwsem`, `ci->i_ceph_lock`, `ci->i_ceph_flags`, and `CEPH_I_ODIRECT_BIT`.

## Control Flow
- Buffered read starts by taking `inode->i_rwsem` for read, checking `CEPH_I_ODIRECT`, and returning immediately if direct I/O is already blocked.
- If buffered read races with direct I/O mode, it drops the read lock, takes the write lock, clears `CEPH_I_ODIRECT`, waits for in-flight direct I/O with `inode_dio_wait`, then downgrades to a read lock.
- Buffered write takes `i_rwsem` for write, calls `ceph_block_o_direct`, and holds exclusivity until `ceph_end_io_write`.
- Direct I/O starts symmetrically: take read lock, return if `CEPH_I_ODIRECT` is set, otherwise promote through write lock, set `CEPH_I_ODIRECT`, wait for buffered dirty data with `filemap_write_and_wait`, and downgrade to read lock.
- End functions only release the lock level acquired by the corresponding start function.

## Dependencies
- Linux synchronization and filesystem APIs: killable rwsem acquisition, `downgrade_write`, `inode_dio_wait`, `filemap_write_and_wait`, atomic bit operations, and memory barriers around flag updates.
- Ceph inode state from `super.h` and local declarations from `io.h`.

## Integration Points
- Called by CephFS read/write/direct-I/O paths to bracket operations and establish consistent cache/direct access mode.
- Shares `CEPH_I_ODIRECT` with the wider Ceph inode state and depends on `i_rwsem` behavior expected by truncation and buffered write paths.
- Uses page-cache writeback to drain buffered data before allowing direct I/O mode.

## Risks
- Missing a matching end call leaves `i_rwsem` held and can deadlock later I/O or truncation.
- Incorrect memory ordering around `CEPH_I_ODIRECT` could allow buffered and direct paths to overlap with inconsistent cache state.
- `filemap_write_and_wait` drains dirty buffered data but the local FIXME notes that mappings are not explicitly unmapped, so mmap interactions need scrutiny.
- Killable lock acquisition means callers must correctly propagate `-EINTR`-style errors and avoid assuming the I/O mode was entered.

## Test/Build Signals
- Compile coverage requires Ceph inode flag definitions and kernel rwsem/page-cache APIs.
- Runtime signals include concurrent buffered read/write and `O_DIRECT` stress tests, truncation races, signal interruption during lock acquisition, and dirty page writeback before direct writes.
