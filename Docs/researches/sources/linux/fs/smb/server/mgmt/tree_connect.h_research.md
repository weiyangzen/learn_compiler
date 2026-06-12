# Research: sources/linux/fs/smb/server/mgmt/tree_connect.h

## Purpose
`tree_connect.h` defines the KSMBD tree connection data model and declares the API for connecting, looking up, disconnecting, and cleaning up SMB tree connections.

## Important APIs/Data Structures
It defines tree states `TREE_NEW`, `TREE_CONNECTED`, and `TREE_DISCONNECTED`. `struct ksmbd_tree_connect` stores ID, flags, referenced share config, user pointer, list node, maximal access, POSIX extension state, refcount, and current state. `struct ksmbd_tree_conn_status` returns both status and a tree pointer. `test_tree_conn_flag()` checks userspace-supplied connection flags.

## Control Flow
Session setup and SMB2 tree connect paths create tree connections through the declared API. Later SMB commands use lookup to translate TID to a referenced tree, and disconnect/logoff paths release those references.

## Dependencies
The header includes Linux hashtable support and `ksmbd_netlink.h` for tree connection flag values. It forward-declares share, user, connection, work, and session types.

## Integration Points
`tree_connect.c` implements the API. SMB command handlers and session teardown code include the header to manage TID-scoped share access.

## Risks
The `user` pointer is not independently refcounted here and is tied to session lifetime. Callers must call `ksmbd_tree_connect_put()` for successful lookups, or tree/share references leak.

## Test/Build Signals
Build coverage comes from SMB2 command and session code. Runtime tests should cover lookup only after the tree reaches `TREE_CONNECTED`, flag checks, and put/disconnect balancing.
