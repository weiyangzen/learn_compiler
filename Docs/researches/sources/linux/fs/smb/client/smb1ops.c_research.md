# Research: sources/linux/fs/smb/client/smb1ops.c

## Purpose
This file adapts the generic CIFS client to SMB1/CIFS semantics by filling `struct smb_version_operations` and `struct smb_version_values`. It implements SMB1-specific request cancellation, credit accounting, MID allocation, path/file info fallback chains, Unix extension negotiation, size negotiation, directory enumeration, reparse integration, node creation, and reconnect-sensitive status checks.

## Important APIs/Data Structures
- `smb1_operations` is the central operation table consumed by generic CIFS code.
- `smb1_values` describes SMB1 constants such as header size, lock types, capability bits, and protocol ID.
- `reset_cifs_unix_caps()` negotiates CIFS Unix extension capabilities and updates mount flags.
- `cifs_query_path_info()`, `cifs_query_file_info()`, `smb_set_file_info()`, and `cifs_queryfs()` implement layered fallback behavior across NT SMBs, TRANS2, old query commands, and Unix extensions.
- `cifs_make_node()` chooses Unix extensions, SFU emulation, or reparse-point mknod.
- `cifs_get_next_mid()` allocates SMB1 16-bit multiplex IDs while avoiding pending collisions.

## Control Flow
Most functions are small wrappers around lower-level `CIFSSMB*` command implementations. Request cancellation chooses a lock-cancel request for blocking Windows locks or an `SMB_COM_NT_CANCEL` header rewrite otherwise. Query path info tries richer NT/TRANS2 paths first, falls back to directory search or legacy query information, and optionally fetches WSL EAs for reparse points. Set-file-info prefers existing writable handles, then path-based set info, then open-by-path set info, and finally legacy setattr where required by non-NT servers.

## Dependencies
The file depends on CIFS globals, mount context, Unicode/path conversion, SMB1 command functions declared in `smb1proto.h`, SMB/NT error constants, and reparse helpers. Optional behavior depends on `CONFIG_CIFS_XATTR` and `CONFIG_CIFS_DFS_UPCALL`.

## Integration Points
This is the SMB1 binding layer for generic CIFS VFS operations. The generic client calls function pointers in `smb1_operations`; this file routes them to SMB1 command builders, transport helpers, reparse parsing, ACL helpers, symlink emulation, and statistics reporting. It also bridges reparse buffer extraction for SMB1 IOCTL responses.

## Risks
SMB1 compatibility paths are broad and server-dependent. Fallback ordering must preserve semantics for old LANMAN/non-NT servers, Unicode-disabled sessions, wildcard paths, read-only attributes, Unix extensions, and reparse-point metadata. MID exhaustion and collision handling can force reconnect. The operation table must stay complete and consistent with generic CIFS expectations.

## Test/Build Signals
Build signals include successful SMB1 legacy compilation and operation table initialization. Runtime validation should cover negotiation, tree connect/disconnect, read/write sizing, path query fallbacks, set attribute/time behavior on NT and non-NT servers, Unix extension capability negotiation, reparse mknod, DFS symlink fallback, oplock response, and share-deleted reconnect detection.
