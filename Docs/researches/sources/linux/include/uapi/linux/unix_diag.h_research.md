# Research: sources/linux/include/uapi/linux/unix_diag.h

## Purpose
This header defines the Unix-domain socket diagnostic netlink ABI used to query AF_UNIX socket state and metadata.

## Important APIs/Data Structures
`struct unix_diag_req` carries family, protocol, state mask, inode filter, show mask, and cookie. `UDIAG_SHOW_*` flags request name, VFS, peer, pending connection, queue length, memory, and UID details. `struct unix_diag_msg` is the base reply. Attributes include `UNIX_DIAG_NAME`, `UNIX_DIAG_VFS`, `UNIX_DIAG_PEER`, `UNIX_DIAG_RQLEN`, `UNIX_DIAG_MEMINFO`, `UNIX_DIAG_SHUTDOWN`, and `UNIX_DIAG_UID`. `unix_diag_vfs` and `unix_diag_rqlen` define nested payloads.

## Control Flow
Userspace submits a diagnostic request with desired state and show flags. The kernel returns one or more messages with optional attributes according to the request mask.

## Dependencies
It includes `linux/types.h`.

## Integration Points
It integrates AF_UNIX with generic socket diagnostic tooling and netlink parsers.

## Risks
Attribute parsing must tolerate optional and future attributes. Cookies and inode filters are part of the stable diagnostic contract and must be compared carefully.

## Test/Build Signals
Build signals include netlink diagnostic clients compiling against the structures. Runtime signals include successful AF_UNIX dumps with selected optional attributes and consistent queue length or peer data.
