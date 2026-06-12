# Research: sources/linux/fs/smb/common/smbglob.h

## Purpose
This common header holds cross-version SMB protocol sizing and dialect metadata helpers. It is shared by SMB code that needs to reason about negotiated version capabilities, RFC1001/RFC1002 length prefixes, and common SMB dialect string names.

## Important APIs/Data Structures
`struct smb_version_values` is the central data structure. It records dialect string/protocol id, lock commands, capabilities, max read/write/transaction sizes, credits, lock type constants, header sizes, response sizes, feature capability flags, signing modes, and create-context sizes. Inline helpers `get_rfc1002_len()` and `inc_rfc1001_len()` parse and update the 24-bit length in a big-endian NetBIOS session header. Macros define dialect strings and buffer size defaults.

## Control Flow
The helpers are simple inline operations: read a big-endian 32-bit header and mask to 24 bits, or add a byte count to that header. The version-value structure is populated elsewhere and then consulted by request processing, response sizing, and capability negotiation.

## Dependencies
The header depends on endian helpers `be32_to_cpu()` and `be32_add_cpu()`, fixed endian types, and `size_t`. It assumes the buffer passed to the RFC helpers contains at least four bytes of network-session header.

## Integration Points
Connection receive and send paths use the RFC length helpers. Dialect negotiation and command handlers use `struct smb_version_values` through the connection object to determine supported sizes and features.

## Risks
The RFC helpers operate on raw `void *` buffers and assume alignment/length are safe. Incorrect `smb_version_values` settings can cascade into invalid credit grants, oversized I/O, incorrect header interpretation, or unsupported create-context parsing.

## Test/Build Signals
Build signals are successful inclusion by both common and server code. Runtime signals include valid RFC1002 length handling in receive/write paths, dialect negotiation tests for SMB 2.x/3.x strings, and large I/O tests around `CIFS_DEFAULT_IOSIZE`.
