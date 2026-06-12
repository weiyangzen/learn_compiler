# Research: sources/linux/fs/smb/client/smb1pdu.h

## Purpose
This header is the SMB1/CIFS wire-format catalog. It defines command numbers, flags, capabilities, request/response structures, transaction formats, query/set info levels, Unix extension layouts, DFS referral layouts, ACL/xattr support structures, and legacy constants used by SMB1 command builders and parsers.

## Important APIs/Data Structures
- Command constants include core SMB commands, TRANS2 commands, and NT transact commands.
- Header and session definitions include SMB flags, `SMB_NEGOTIATE_RSP`, `SESSION_SETUP_ANDX`, security modes, capabilities, and `GUEST_LOGIN`.
- File operation structures include open, read, write, lock, rename, delete, mkdir, query/set information, IOCTL, ACL, and change-notify PDUs.
- Transaction structures include `trans2_req`, `smb_t2_req`, `trans2_resp`, and `smb_t2_rsp`.
- Metadata structures include `FILE_ALL_INFO`, `FILE_UNIX_BASIC_INFO`, `FILE_SYSTEM_UNIX_INFO`, POSIX ACL structures, DFS referral structures, EA/xattr structures, and Minshall-French symlink structures.

## Control Flow
The header has no executable flow, but it shapes the parsing flow of SMB1 code. Callers select a command or info level, cast a buffer to the corresponding packed request or response structure, then use byte-count and offset fields to locate variable-length parameters and data.

## Dependencies
This file assumes Linux fixed-width integer and endian types. It is included by SMB1 implementation files through `smb1proto.h` and command-specific code. Many fields are explicitly little-endian on the wire, while RFC1002 framing around SMB messages is handled elsewhere.

## Integration Points
Every SMB1 command builder/parser depends on these definitions: session setup, tree connect, file I/O, directory search, DFS referrals, Unix extensions, ACLs, xattrs, reparse IOCTLs, and legacy compatibility paths. `smb1ops.c` also uses capability, lock, open, and attribute constants from this header to fill the version operation table.

## Risks
Packed wire structures are fragile: layout, padding, endian annotations, and info-level constants must match protocol expectations exactly. Changing a shared constant can affect many commands. Some legacy definitions overlap or differ by server dialect, so command code must pair structures with the correct negotiated capabilities.

## Test/Build Signals
Compile coverage across SMB1 files is the main build signal. Runtime validation comes from interoperability with SMB1 servers across session setup, file I/O, directory enumeration, DFS, Unix extensions, ACLs, xattrs, and reparse IOCTLs. Structure-size or offset regressions usually appear as malformed packet errors or server `INVALID_PARAMETER` responses.
