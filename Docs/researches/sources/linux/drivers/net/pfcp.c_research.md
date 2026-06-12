# Research: sources/linux/drivers/net/pfcp.c

## Purpose
This file implements a PFCP tunnel netdevice for receiving PFCP-encapsulated traffic on UDP port 8805 and delivering it through a metadata-bearing virtual interface.

## Important APIs/Data Structures
- `struct pfcp_dev` stores list membership, UDP socket, netdevice, net namespace, and GRO cells.
- `struct pfcp_net` tracks PFCP devices per network namespace.
- `pfcp_encap_recv()` is the UDP tunnel receive callback.
- `pfcp_link_ops` registers the `pfcp` rtnetlink link kind.
- `pfcp_net_ops` manages per-netns PFCP state.

## Control Flow
Module init registers per-netns operations, then the rtnetlink link type. Newlink stores the target link netns, creates a UDP socket bound to PFCP port with `pfcp_encap_recv()` as the tunnel callback, registers the netdevice, and links it into the namespace list. Receive validates header availability, fetches PFCP metadata storage from a tunnel dst, distinguishes session versus node messages based on the SEID flag, sets PFCP tunnel options, strips the PFCP header, attaches metadata dst, resets headers, assigns the PFCP netdev, and submits to GRO cells. Netns exit deletes all PFCP devices.

## Dependencies
It depends on UDP tunnel APIs, rtnetlink link registration, pernet operations, GRO cells, PFCP header/metadata helpers from `<net/pfcp.h>`, and generic netdevice stats helpers.

## Integration Points
Userspace creates `kind pfcp` rtnetlink devices. The device receives PFCP packets from the kernel-owned UDP socket and exposes metadata to later tunnel/classifier paths via `IP_TUNNEL_PFCP_OPT_BIT`.

## Risks
Only IPv4 socket creation is shown here; namespace and socket lifetime are tied to netdevice teardown. Receive drops packets on short headers, missing metadata allocation, or pull failure. Correct metadata interpretation depends on PFCP header helpers and network byte-order handling outside this file.

## Test/Build Signals
Signals include module init/exit, per-netns list creation and cleanup, rtnetlink `pfcp` device create/delete, UDP port bind conflicts, PFCP session/node packet receive, metadata option propagation, GRO delivery, and stats reporting through `dev_get_tstats64`.
