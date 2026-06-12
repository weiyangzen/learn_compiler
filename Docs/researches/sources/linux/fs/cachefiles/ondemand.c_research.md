# Research: sources/linux/fs/cachefiles/ondemand.c

## Purpose
`ondemand.c` implements CacheFiles on-demand read mode, where cache misses are delegated to a userspace daemon. It manages kernel-to-daemon requests, anonymous object file descriptors, open/read/close message lifecycles, daemon recovery, and user completion notifications.

## Important APIs and Data Structures
Important structures are `struct cachefiles_req`, `struct cachefiles_ondemand_info`, `struct ondemand_anon_file`, and request payloads from the cachefiles UAPI such as `cachefiles_open` and `cachefiles_read`. The file uses two xarrays in `struct cachefiles_cache`: `reqs` for pending messages and `ondemand_ids` for object IDs.

Public functions include `cachefiles_ondemand_copen()`, `cachefiles_ondemand_restore()`, `cachefiles_ondemand_daemon_read()`, `cachefiles_ondemand_init_object()`, `cachefiles_ondemand_clean_object()`, `cachefiles_ondemand_init_obj_info()`, `cachefiles_ondemand_deinit_obj_info()`, and `cachefiles_ondemand_read()`.

## Control Flow
When an object is initialized in on-demand mode, `cachefiles_ondemand_init_object()` sends an `OPEN` request. Daemon reads select `CACHEFILES_REQ_NEW` requests fairly from the xarray. For `OPEN`, `cachefiles_ondemand_get_fd()` allocates an object ID, anonymous inode file, and userspace fd, then embeds the fd in the message. The daemon replies with `copen <id>,<size>`; `cachefiles_ondemand_copen()` updates object size, data/no-data flags, and object state.

For missing cached data, `cachefiles_ondemand_read()` sends a `READ` request and waits until userspace writes data through the anonymous fd and calls `CACHEFILES_IOC_READ_COMPLETE`. Close and cleanup send `CLOSE`, cancel pending requests, mark objects dropping, and wait for reopen work to finish.

## Dependencies
The file depends on anon inode files, xarray allocation, wait queues, completions, fscache workqueue, CacheFiles direct write helpers, daemon command dispatch, and cachefiles UAPI opcodes/ioctl definitions.

## Integration Points
`daemon.c` dispatches `copen`, `restore`, and daemon reads here. `io.c` calls on-demand read during cache miss preparation. `namei.c` and `interface.c` initialize and clean object on-demand state. The anonymous fd write path writes into the normal backing cache file through `__cachefiles_write()`.

## Risks
The code is race-sensitive: daemon death versus enqueue, fd release versus `copen`, close requests versus daemon reads, and object dropping versus pending requests. Memory barriers and xarray locks are used to avoid orphan requests. Incorrect object state transitions can hang reads waiting for completions that userspace can no longer deliver.

## Test and Build Signals
Build requires `CONFIG_CACHEFILES_ONDEMAND`. Runtime signals include `bind ondemand`, daemon receiving `OPEN`/`READ`/`CLOSE` messages, valid anonymous fds, successful `copen`, successful `CACHEFILES_IOC_READ_COMPLETE`, recovery through `restore`, and interrupted waits returning clean errors rather than hanging.
