# Research: sources/linux/fs/smb/common/smb2pdu.h

## Purpose
This header defines SMB2/SMB3 protocol command numbers, constants, capabilities, packed wire structures, create contexts, negotiate contexts, ioctl payloads, information classes, lease/oplock structures, and access masks. It is the central shared SMB2 PDU contract for code that builds or parses SMB2 and SMB3 network frames.

## Important APIs/Data Structures
- Command constants in host and little-endian forms, including negotiate, session setup, tree connect, create, close, read, write, lock, ioctl, query directory, query info, set info, and oplock break.
- Common headers: `smb2_hdr`, `smb3_hdr_req`, `smb2_pdu`, `smb2_err_rsp`, `smb2_transform_hdr`, `smb2_compression_hdr`, and compression payload structures.
- Connection/session/tree messages: negotiate request/response and contexts, session setup request/response, logoff, tree connect/disconnect, remoted identity contexts, share flags, and capabilities.
- I/O messages: create request/response and create contexts, close, read, write, flush, lock, echo, query directory, query info, set info, change notify, ioctl, copychunk, resume key, and network interface info.
- Security and access data: desired access masks, share access, create disposition/options, security info flags, file information classes, lease/oplock structures, and POSIX query info.

## Control Flow
The header has no executable control flow. Consumers instantiate these packed structures, fill fields using the appropriate endian helpers, append variable-length buffers or contexts, and send them through transport. Receive paths validate protocol IDs, structure sizes, offsets, counts, and lengths before reading response fields through these layouts.

## Dependencies
The header depends on `<linux/types.h>`, `<linux/build_bug.h>`, endian conversion macros, packed-struct annotations, flexible array helpers, counted-by annotations, and static assertions. It also depends conceptually on MS-SMB2 and related protocol specifications for exact field order and semantics.

## Integration Points
`transport.c` sends and receives requests whose buffers are shaped by this header. SMB2/SMB3 operation vectors, negotiate/session setup, encryption/compression, read/write, create/lease handling, ioctl, directory enumeration, query/set info, xattr/security descriptor handling, and multichannel/RDMA features all use these constants and layouts.

## Risks
- Wire structs must remain packed and protocol-accurate; even small field changes can break interoperability.
- Variable-length arrays, offsets, and counts require rigorous bounds checks in consumers because the header only defines shapes.
- Mixed host-endian and little-endian constants coexist; using the wrong variant can silently generate invalid PDUs.
- Some fields are opaque handles or reserved/MBZ values, so consumers must avoid transforming or populating them incorrectly.
- Protocol evolution in SMB 3.1.1 and later can require new negotiate contexts, capabilities, compression/signing/encryption algorithms, or flags without breaking older dialects.

## Test/Build Signals
Build signals include successful compilation of all SMB2 users and static assertions on create, rename, and link context layouts. Runtime signals should cover dialect negotiation, SMB 3.1.1 negotiate contexts, session setup, tree connect, encrypted/compressed frames, create with leases/durable handles/POSIX contexts, read/write, copychunk/ioctl, query directory/info, security info requests, oplock/lease breaks, and network interface queries against Windows and Samba servers.
