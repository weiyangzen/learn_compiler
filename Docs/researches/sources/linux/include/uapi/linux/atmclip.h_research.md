# Research: sources/linux/include/uapi/linux/atmclip.h

## Purpose
`atmclip.h` defines Classical IP over ATM constants and the ioctl for creating CLIP network interfaces.

## Important APIs/Data Structures
Constants include RFC 1483 LLC header length, RFC 1626 default MTU, default idle timer, and check interval. `SIOCMKCLIP` creates an IP-over-ATM CLIP interface.

## Control Flow
Userspace creates a CLIP interface with `SIOCMKCLIP`, then relies on ATM ARP control and socket setup to resolve IP peers and establish ATM VCs.

## Dependencies
The header includes `linux/sockios.h` and `linux/atmioc.h`.

## Integration Points
It integrates CLIP utilities with ATM interface management and `atmarp.h` control flows.

## Risks
The ioctl creates network interfaces with ATM-specific defaults; MTU and idle-timer assumptions may not match all deployments. The header itself does not define ARP resolution.

## Test/Build Signals
Signals include CLIP tool compilation, interface creation tests, default MTU checks, and end-to-end IP-over-ATM connectivity tests.
