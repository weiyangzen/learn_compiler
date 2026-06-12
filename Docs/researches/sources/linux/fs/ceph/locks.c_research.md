# Research: sources/linux/fs/ceph/locks.c

## Purpose
- Implements CephFS POSIX byte-range locks and BSD flock operations by coordinating local VFS lock state with authoritative MDS filelock requests.
- Encodes active locks for MDS reconnect/session recovery and manages private lock references that protect inode/cap state while locks exist.

## Important APIs/Data Structures
- Public APIs are `ceph_flock_init`, `ceph_lock`, `ceph_flock`, `ceph_count_locks`, `ceph_encode_locks_to_buffer`, and `ceph_locks_to_pagelist`.
- Internal helpers include `secure_addr`, `ceph_fl_copy_lock`, `ceph_fl_release_lock`, `ceph_lock_message`, `ceph_lock_wait_for_completion`, `try_unlock_file`, and `lock_to_ceph_filelock`.
- Key structures are `struct file_lock`, `struct file_lock_operations`, `struct ceph_mds_request`, `struct ceph_filelock`, `struct ceph_pagelist`, `struct file_lock_context`, and `struct ceph_inode_info`.
- Lock identity uses `lock_secret` XORed with the VFS owner pointer and has the high bit set so the MDS can treat owner as sufficient identity.

## Control Flow
- Initialization seeds `lock_secret` with random bytes.
- `ceph_lock` validates POSIX lock flags and inode shutdown/error state, maps `GETLK`/`SETLK`/`SETLKW` and lock type to Ceph MDS op/type fields, optimizes unlock through local `try_unlock_file`, sends the MDS lock request, and installs the local POSIX lock after MDS success.
- `ceph_flock` follows the same pattern for `FL_FLOCK`, using flock rule encoding and `locks_lock_file_wait` for local state.
- `ceph_lock_message` optionally pre-bumps filelock references for set-lock operations, builds the MDS request with owner/pid/start/length/wait/type fields, submits and waits, and decodes `GETFILELOCK` replies back into the VFS lock struct.
- Blocking lock waits use `ceph_lock_wait_for_completion`; if interrupted before completion, it marks the original request aborted when possible and sends an interrupt/unlock request to the MDS before waiting for safe completion.
- Recovery encoding first counts locks in VFS lock lists, converts each lock to `struct ceph_filelock`, and appends fcntl count/list then flock count/list into a Ceph pagelist.

## Dependencies
- Linux file-locking APIs: `locks_lock_file_wait`, `posix_lock_file`, `locks_inode_context`, `for_each_file_lock`, `file_lock_operations`, lock flags, and lock type helpers.
- CephFS MDS client request APIs, inode cap/error state, pagelist append support, and Ceph protocol constants for filelock rules and operations.
- Randomness from `get_random_bytes` and standard synchronization around inode and lock-context state.

## Integration Points
- VFS lock callbacks call `ceph_lock` for POSIX locks and `ceph_flock` for flock locks.
- MDS receives all authoritative lock state via `CEPH_MDS_OP_SETFILELOCK` and `CEPH_MDS_OP_GETFILELOCK`; local VFS locks are updated only after MDS success.
- `ceph_fl_lock_ops` keeps inode references and `i_filelock_ref` aligned with copied/released file locks, and clears `CEPH_I_ERROR_FILELOCK` once the final local lock disappears.
- Reconnect logic can call count/encode/pagelist helpers to serialize current local locks back to the MDS.

## Risks
- Local and remote lock state can diverge if MDS success is followed by local deadlock/error; code attempts to undo remote locks, but undo failures need monitoring.
- Interruptible blocking locks are race-prone; the original request may complete while the client prepares an abort/unlock request.
- Owner identity is derived from kernel pointer values hidden by `lock_secret`; correctness depends on stable owner pointers for the life of locks and secret initialization before use.
- `i_filelock_ref` protects cap trimming windows; missing reference accounting would risk losing auth caps while locks are being installed.
- Encoding helpers must be called with stable counts and lock-context serialization or they can hit `-ENOSPC` if lock lists grow between count and encode.

## Test/Build Signals
- Build coverage requires Linux filelock APIs, Ceph MDS client structs, `struct ceph_filelock`, and pagelist support.
- Runtime signals include `fcntl` `F_GETLK`/`F_SETLK`/`F_SETLKW`, `flock`, unlock idempotence, interrupted blocking locks, local deadlock undo, session reconnect with active locks, and shutdown/error paths returning `-ESTALE` or `-EIO`.
