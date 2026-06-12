# Research: sources/linux/drivers/dma-buf/sync_file.c

## Purpose
`sync_file.c` implements the sync-file abstraction: an anonymous-inode file that packages one fence or a merged set of fences into an FD that userspace and kernel subsystems can pass around.

## Important APIs/Data Structures
- `struct sync_file` from the public header is populated here with:
  - `file`,
  - `fence`,
  - waitqueue and callback state,
  - optional user-visible name.
- Exported helpers:
  - `sync_file_create()`
  - `sync_file_get_fence()`
  - `sync_file_get_name()`
- IOCTL handlers:
  - `SYNC_IOC_MERGE`
  - `SYNC_IOC_FILE_INFO`
  - `SYNC_IOC_SET_DEADLINE`

## Control Flow
- `sync_file_alloc()` creates an anonymous inode file and initializes wait/callback state.
- `sync_file_create()` takes an additional fence reference and returns a new sync-file object.
- `poll()` installs a fence callback on first use, wakes waiters when the fence signals, and returns `EPOLLIN` for completed fences.
- `SYNC_IOC_MERGE` imports another sync-file FD, merges both fence graphs via `dma_fence_unwrap_merge()`, and returns a new sync-file FD.
- `SYNC_IOC_FILE_INFO` counts unwrapped member fences, optionally fills an array of `sync_fence_info`, and synthesizes aggregate status and a name.
- `SYNC_IOC_SET_DEADLINE` forwards a deadline hint to the wrapped fence object.

## Dependencies
- Anonymous inode/file APIs.
- DMA-fence core plus `dma-fence-unwrap` helpers for merged fences.
- UAPI sync-file structures (`sync_merge_data`, `sync_file_info`, `sync_set_deadline`).

## Integration Points
- `sw_sync.c` depends on this file to package software fences into FDs.
- Any dma-fence producer can use `sync_file_create()` to expose its fence to userspace.
- Any dma-fence implementation that supports `set_deadline` can receive deadlines through this file interface.

## Risks
- `sync_file_fdget()` validates by exact file-operations pointer match; stale or wrong FDs fail hard.
- `SYNC_IOC_FILE_INFO` allocates an array sized by the number of unwrapped member fences, so very large merged graphs increase allocation cost.
- Poll callback removal depends on `POLL_ENABLED` state being consistent with callback registration.

## Test/Build Signals
- `EXPORT_SYMBOL()` on the creation and lookup helpers marks this as shared infrastructure.
- Build success implies dma-fence unwrap support is available.
- Runtime signals include working `poll()`, merge IOCTLs, and file-info enumeration from userspace.
