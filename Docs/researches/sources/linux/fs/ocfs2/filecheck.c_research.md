# Research: sources/linux/fs/ocfs2/filecheck.c

## Purpose

`filecheck.c` implements OCFS2 online file check sysfs support. It creates a per-filesystem `filecheck` kobject with `check`, `fix`, and `set` attributes, queues recent check/fix requests and results, and invokes inode loading with filecheck flags to validate or repair a requested inode.

## Important APIs/Data Structures

- `struct ocfs2_filecheck_entry` records one request: inode number, operation type, done bit, status code, and list link.
- `struct ocfs2_filecheck_args` stores parsed sysfs input as either an inode number or queue length.
- `struct ocfs2_filecheck` from the header tracks the entry list, spinlock, maximum size, current size, and completed count.
- Sysfs objects are driven by `ocfs2_filecheck_ops`, `ocfs2_ktype_filecheck`, and the `check`, `fix`, and `set` attributes.
- Public lifecycle APIs are `ocfs2_filecheck_create_sysfs` and `ocfs2_filecheck_remove_sysfs`.

## Control Flow

Creation allocates `struct ocfs2_filecheck`, initializes its list and spinlock, sets the default maximum to `OCFS2_FILECHECK_MINSIZE`, attaches the kobject under the device kset, and stores the state in `osb->osb_fc_ent`. Removal deletes and puts the kobject, waits for release completion, then frees completed entries and the filecheck state.

Writes to `set` parse a positive integer and adjust the maximum queue length within allowed bounds, deleting old completed entries if shrinking. Writes to `check` or `fix` parse an inode number, allocate a queue entry, reject duplicate pending requests, make room by deleting an old completed entry when possible, mark the new entry in progress, and then synchronously handle it. Handling calls `ocfs2_iget` with `OCFS2_FI_FLAG_FILECHECK_CHK` or `OCFS2_FI_FLAG_FILECHECK_FIX`; status is mapped into filecheck error codes.

Reads from `set` return the current queue maximum. Reads from `check` or `fix` emit a small table containing inode number, done state, and error string for entries of that type.

## Dependencies

This file depends on Linux kobject/sysfs, list, spinlock, module, slab, sysctl, and OCFS2 inode loading. It includes OCFS2 stack and filesystem headers for flags and superblock state. The actual validation/repair semantics are delegated to `ocfs2_iget` and inode code.

## Integration Points

Mount setup calls `ocfs2_filecheck_create_sysfs`, and unmount calls `ocfs2_filecheck_remove_sysfs`. Userspace interacts through sysfs attributes. Inode read/check logic integrates through `OCFS2_FI_FLAG_FILECHECK_CHK` and `OCFS2_FI_FLAG_FILECHECK_FIX`.

## Risks

The sysfs store path handles requests synchronously, so slow inode checks can block the writing task. Queue accounting relies on `fc_size` and `fc_done` staying consistent under the spinlock. Freeing asserts that all entries are done, so teardown during an unfinished request would be fatal. Input parsing uses a fixed 24-byte buffer and requires count bounds to prevent overflow. Error-code mapping assumes filecheck errors stay in the declared contiguous range.

## Test/Build Signals

Build signals include successful compilation with sysfs/kobject support. Runtime signals include creation and removal of the `filecheck` sysfs directory, valid output from `check`, `fix`, and `set`, rejection of invalid input, duplicate pending request handling, queue shrink/growth behavior, and correct status reporting for valid, invalid, read-only, corrupt, and unsupported inode cases.
