# Research: sources/linux/tools/testing/selftests/net/timestamping.c

## Purpose

`timestamping.c` is a standalone demonstration and selftest helper for Linux socket timestamping. It sends PTP-like UDP multicast sync packets and prints receive, transmit, software, hardware, error-queue, and legacy socket timestamp information according to command-line options.

## Important APIs/Data Structures

- Static payloads `sync` and `sync_v2` model PTPv1 and PTPv2 Sync messages.
- `struct so_timestamping` and `struct hwtstamp_config` configure `SO_TIMESTAMPING` and `SIOCSHWTSTAMP`.
- `sendpacket` emits PTP payloads with `sendto`.
- `recvpacket` uses `recvmsg` with optional `MSG_ERRQUEUE` and passes control messages to `printpacket`.
- `printpacket` decodes `SOL_SOCKET` control messages (`SO_TIMESTAMP`, `SO_TIMESTAMPNS`, `SO_TIMESTAMPING`) and `IPPROTO_IP` messages (`IP_RECVERR`, `IP_PKTINFO`), and can query `SIOCGSTAMP` or `SIOCGSTAMPNS`.

## Control Flow

`main` parses an interface name, optional PHC index, and timestamping options. It opens a UDP IPv4 socket, gets the interface address with `SIOCGIFADDR`, configures hardware timestamping via `SIOCSHWTSTAMP` based on requested TX/RX hardware flags, binds to PTP event port 319, binds the socket to the interface, joins multicast group `224.0.1.130`, optionally enables multicast loopback, enables requested timestamp socket options, and prints the effective option state.

The program then runs indefinitely. Every five-second boundary it sends one PTP payload. Between sends, it waits in `select` for regular data or error-queue readiness. When readable or error-ready, it calls `recvpacket` for both normal receive and error queue so TX timestamp notifications can be observed.

## Dependencies

The file depends on Linux timestamping headers and ioctls: `<linux/net_tstamp.h>`, `<linux/errqueue.h>`, `<linux/sockios.h>`, `SIOCSHWTSTAMP`, `SIOCGSTAMP`, and `SIOCGSTAMPNS`. Runtime requires an IPv4-configured network interface, multicast support, and privileges/capabilities sufficient to configure hardware timestamping and bind to the selected interface.

## Integration Points

This program integrates with NIC driver hardware timestamp support, the kernel timestamping socket API, multicast networking, and PTP-style packet flows. It is useful both in selftests and as a manual diagnostic for driver timestamp capabilities because it prints requested versus accepted hardware timestamp settings.

## Risks

The program intentionally runs forever and must be externally stopped. Hardware timestamp configuration can fail or be adjusted by drivers, so tests must interpret the printed requested/got values rather than assuming exact hardware behavior. It is IPv4-only despite PTPv2 payload support. `inet_ntoa` and printed diagnostics make it a diagnostic tool rather than a structured machine-readable test.

## Test/Build Signals

Build success produces a simple C executable. Runtime signals are textual: successful `SIOCSHWTSTAMP` reporting, `getsockopt` dumps for enabled options, periodic `sent` lines, decoded receive control messages, and error-queue timestamp reports. Fatal setup errors call `bail` and exit nonzero.
