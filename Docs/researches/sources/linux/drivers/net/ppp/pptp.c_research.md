# Research: sources/linux/drivers/net/ppp/pptp.c

## Purpose
`pptp.c` implements the Point-to-Point Tunneling Protocol data path as a PPPoX protocol over GRE. It creates PF_PPPOX/PX_PROTO_PPTP sockets, maps local call IDs to sockets, encapsulates PPP frames in PPTP GRE and IPv4 headers, receives matching GRE packets, and connects sockets to the generic PPP channel layer.

## Important APIs/Data Structures
- `callid_bitmap` and `callid_sock` track local call-ID allocation and RCU-protected lookup.
- `chan_lock` serializes call-ID table updates.
- `struct pptp_opt` stored inside `struct pppox_sock` carries source/destination addresses, call IDs, sequence/ack numbers, and PPP compression flags.
- `pptp_chan_ops` provides PPP channel transmit and PPP flag ioctl handling.
- `pptp_ops` defines socket bind, connect, release, getname, and ioctl support.
- `gre_pptp_protocol` registers the GRE receive handler for PPTP.

## Control Flow
Module initialization allocates the call-ID socket table, registers a GRE protocol handler, registers the socket proto, and registers a PPPoX protocol. `pptp_bind()` allocates or reserves a local call ID and marks the socket bound. `pptp_connect()` validates the remote call ID/address, checks for duplicate destinations, resolves a route, sets PPP channel MTU/header length, registers the channel, and marks the socket connected. `pptp_xmit()` routes to the peer, grows headroom if needed, applies PPP address/control/protocol-field compression rules, builds a PPTP GRE header with sequence and optional ack, builds an IPv4 header, and sends through `ip_local_out()`. Receive enters through GRE, validates PPTP GRE flags, finds the socket by call ID and source IP, and passes the skb to the socket backlog where sequencing, ack tracking, and PPP header restoration happen before `ppp_input()`.

## Dependencies
The driver depends on PPPoX, generic PPP channels, IPv4 routing, GRE protocol registration, socket security flow classification, RCU, spinlocks, and kernel skb/IP helpers.

## Integration Points
It registers with the generic PPPoX dispatcher as `PX_PROTO_PPTP` and with GRE as `GREPROTO_PPTP`. The PPP layer invokes `pptp_xmit()` through `ppp_channel`. Userspace configures local and remote PPTP addresses through `sockaddr_pppox` bind/connect and controls PPP compression flags through PPP ioctls.

## Risks
Call-ID lookup is global rather than per-netns, so table lifetime and uniqueness are central. GRE sequence handling allows LCP echo packets in some out-of-order cases but drops unexpected payloads. Transmit owns and frees skb data on both route/headroom failures and success paths, so ownership assumptions must remain stable. Route-derived MTU subtracts `PPTP_HEADER_OVERHEAD`; route changes after connect are handled only per transmit route lookup.

## Test/Build Signals
Build signals include GRE, IPv4, PPP, and PPPoX availability. Runtime signals include the init log with `PPTP_DRIVER_VERSION`, successful `gre_add_protocol()`, successful `register_pppox_proto(PX_PROTO_PPTP, ...)`, call-ID allocation on bind, PPP channel registration on connect, and GRE packets accepted only with the required PPTP key/protocol/flag shape.
