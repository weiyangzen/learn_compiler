# Research: sources/linux/fs/9p/v9fs.h

## Purpose
Defines core 9P filesystem-private types, flags, defaults, and helper macros.

## Important APIs/data structures
Important structures include `struct v9fs_session_info`, `struct v9fs_inode`, and `struct v9fs_context`. It defines access mode flags, cache mode flags, protocol helpers such as `v9fs_proto_dotl`/`v9fs_proto_dotu`, default user/aname/uid/gid values, qid-to-inode helpers, and `V9FS_I` conversion.

## Control flow
There is no standalone runtime flow, but the inline helpers classify protocol and map VFS objects to session/inode-private state.

## Dependencies
Depends on Linux netfs, rwsem, user namespace ID types, and net/9p protocol/client definitions.

## Integration points
Included by all 9P implementation files as the shared contract for session state, mount flags, inode embedding, and cache/protocol decisions.

## Risks
Flag bit layout must remain consistent with parser and users. The embedded `netfs_inode` affects allocation/free paths and address-space operations. Incorrect qid-to-inode mapping can create inode aliasing.

## Test/build signals
Build signals are all 9P objects compiling against this header; runtime signals are consistent protocol/cache/access decisions across mount, inode, and file paths.
