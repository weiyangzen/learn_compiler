# Research: sources/linux/fs/smb/server/ksmbd_work.c

## Purpose
This file manages per-request work objects, the ksmbd I/O workqueue, and response iovec construction. It provides allocation/free paths for `struct ksmbd_work` and helpers that pin response buffers into the outgoing vector list with correct RFC1001 length accounting.

## Important APIs/Data Structures
Public APIs include `ksmbd_alloc_work_struct()`, `ksmbd_free_work_struct()`, `ksmbd_work_pool_init()`, `ksmbd_work_pool_destroy()`, `ksmbd_workqueue_init()`, `ksmbd_workqueue_destroy()`, `ksmbd_queue_work()`, `ksmbd_iov_pin_rsp()`, `ksmbd_iov_pin_rsp_read()`, and `allocate_interim_rsp_buf()`. Internals include `work_cache`, `ksmbd_wq`, and `struct aux_read` list entries for auxiliary read buffers.

## Control Flow
Pool init creates a slab cache; workqueue init creates a per-CPU workqueue. Work allocation zeroes a slab object, initializes compound FIDs to `KSMBD_NO_FID`, list heads, and an initial four-entry iovec array. Freeing releases response/request buffers, auxiliary read buffers, transform buffer, iovec storage, async IDs, and the slab object. Response pinning grows the iovec array in chunks, initializes the first vector to the RFC length field when needed, appends payload/aux buffers, and increments the RFC1001 length.

## Dependencies
It depends on workqueues, slab caches, vector I/O, connection async IDA release, and common RFC length helpers from `smbglob.h` through server includes.

## Integration Points
Connection request processing allocates work objects and queues them for SMB command execution. SMB read responses use `ksmbd_iov_pin_rsp_read()` to attach auxiliary payload buffers. Connection write uses the resulting iovec array.

## Risks
Memory ownership is split across `response_buf`, `request_buf`, `tr_buf`, `iov`, and `aux_read_list`; missing one path leaks memory. The free path warns if credentials remain saved. Iovec growth must preserve existing entries and length accounting.

## Test/Build Signals
Build signals include slab/workqueue API compatibility. Runtime signals include successful request allocation under load, compound response iovec construction, read responses with auxiliary buffers, async cancellation ID release, and clean unload without slab leaks.
