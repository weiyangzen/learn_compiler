# Research: sources/linux/include/linux/nfs_fs_i.h

## Purpose
Defines inode-associated lock information for NFS, especially NLM and NFSv4 lock state references.

## Important APIs/Data Structures
`nfs_lock_info` stores an NLM lock owner and a list of lock entries. `nfs4_lock_info` stores an NFSv4 lock state pointer when NFSv4 is enabled.

## Control Flow
Locking code attaches these structures to inode/file lock state and updates them during lock acquire, unlock, and state recovery. This header only supplies storage declarations.

## Dependencies
Forward-declares `nlm_lockowner` and `nfs4_lock_state`; uses list heads.

## Integration Points
Used by NFS file locking paths, NLM integration, and NFSv4 stateful locking.

## Risks
Lock owner and v4 lock state lifetimes are external to this header; consumers must hold the right references while lists are populated.

## Test/Build Signals
Build NFS lock support with and without NFSv4. Tests should include POSIX locks, unlocks, lock-owner reuse, and NFSv4 lock recovery.
