# Research: sources/linux/net/netfilter/nf_nat_ftp.c

## Purpose
`nf_nat_ftp.c` rewrites FTP control-channel address and port commands for NAT and adjusts conntrack expectations for the resulting data connections.

## Important APIs/data structures
- `nat_helper_ftp` registers the FTP NAT helper.
- `nf_nat_ftp_fmt_cmd()` formats replacement PORT, PASV, EPRT, and EPSV payload fragments.
- `nf_nat_ftp()` is published through `nf_nat_ftp_hook`.
- `nf_nat_mangle_tcp_packet()` rewrites TCP payload and updates sequence adjustment.

## Control flow
When the FTP conntrack helper identifies a NAT-relevant command, `nf_nat_ftp()` selects the address where the peer should connect, saves the original expected port, sets the expectation direction opposite the current control direction, and assigns `nf_nat_follow_master`. It reserves a usable port, formats the replacement command syntax, and rewrites the payload. Failure to format or mangle logs an error, removes the expectation, and drops the packet.

## Dependencies
This file depends on FTP conntrack parser types, conntrack expectations, NAT helper registration, generic TCP payload mangling, and NAT expectation follow-master setup.

## Integration points
The FTP conntrack helper calls `nf_nat_ftp_hook` for matched control payload ranges. Module aliases allow NAT helper autoload. A compatibility `ports` module parameter logs that ports are handled by conntrack modules.

## Risks
FTP command syntax differs by command type and address family, so replacement length and formatting must match parser expectations. TCP payload size changes require sequence adjustment. If expectation reservation succeeds but payload rewrite fails, the expectation must be undone to avoid stale openings.

## Test/build signals
Runtime tests should cover active/passive FTP over IPv4 and IPv6, EPRT/EPSV formatting, port collision fallback, sequence-adjusted transfers, and module unload. Build coverage requires FTP conntrack helper and NAT helper support.
