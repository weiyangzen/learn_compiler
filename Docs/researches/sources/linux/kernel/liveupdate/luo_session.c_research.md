# Research: sources/linux/kernel/liveupdate/luo_session.c

## Purpose
`luo_session.c` implements named LUO sessions. A session groups preserved files, exposes an anonymous file descriptor for per-session ioctls, serializes outgoing sessions into KHO memory, and deserializes incoming sessions after kexec.

## Important APIs and Data Structures
`struct luo_session_header` tracks count, session list, rwsem, serialized header/data pointers, and active state. `luo_session_global` has incoming and outgoing headers. Public/internal APIs include `luo_session_create()`, `luo_session_retrieve()`, `luo_session_setup_outgoing()`, `luo_session_setup_incoming()`, `luo_session_deserialize()`, and `luo_session_serialize()`.

## Control Flow
Creating a session allocates a `struct luo_session`, inserts it into the outgoing list with duplicate-name checks, and returns an anon-inode file. Session ioctls preserve file descriptors, retrieve file descriptors, or finish an incoming session. Serialization freezes each outgoing session's file set and writes session names and file-set metadata; failures unfreeze previous sessions. Deserialization recreates incoming session objects and file lists from preserved memory.

## Dependencies
It depends on anon inodes, fd/file APIs, KHO allocation and restore/free, libfdt, LUO ABI structs, rwsems, mutexes, and the file management functions in `luo_file.c`.

## Integration Points
`luo_core.c` calls create/retrieve through `/dev/liveupdate` ioctls and runs setup during boot. Per-session ioctls delegate file operations to `luo_file.c`.

## Risks
Session names must be unique within incoming or outgoing lists. Partial deserialization is treated as unrecoverable and intentionally not unwound. Release behavior differs for outgoing sessions, which unpreserve files, and incoming retrieved sessions, which finish files.

## Test/Build Signals
Tests should cover duplicate session names, maximum session capacity, create/retrieve fd installation, session ioctl size validation, serialization rollback, one-time deserialization behavior, and release cleanup for both outgoing and incoming sessions.
