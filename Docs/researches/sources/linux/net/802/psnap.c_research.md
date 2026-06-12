# Research: sources/linux/net/802/psnap.c

## Purpose
This file implements the SNAP datalink layer over LLC. It allows protocol clients to register 5-byte SNAP descriptors and receive matching frames.

## Important APIs/data structures
- `snap_list` stores registered `struct datalink_proto` clients under RCU.
- `snap_lock` serializes client registration and removal.
- `snap_sap` is the LLC SAP opened at `0xAA`.
- `register_snap_client()` and `unregister_snap_client()` are exported.
- `snap_rcv()` demultiplexes incoming SNAP frames; `snap_request()` prepends descriptors and sends through LLC.

## Control flow
Module init opens the LLC SAP for SNAP. Incoming frames must contain at least a 5-byte descriptor; the receiver looks up a client by descriptor under RCU, pulls the descriptor, resets transport header state, and invokes the registered receive function. Outgoing client requests push the 5-byte descriptor and ask LLC to build/send a UI packet. Registration allocates a datalink object, fills descriptor, receive callback, header length, request callback, and links it into the RCU list.

## Dependencies
The implementation depends on LLC SAP APIs, datalink protocol structures, skb helpers, RCU list traversal, and module lifecycle support.

## Integration points
Protocols that use SNAP call `register_snap_client()` to get a `datalink_proto` with a `request` method. LLC calls `snap_rcv()` for SAP `0xAA` traffic.

## Risks
Duplicate descriptors are rejected by returning `NULL`. Unknown or malformed incoming frames are dropped. Registration uses `GFP_ATOMIC` under a spinlock, so allocation failure is possible. Client receive callbacks must consume or manage the skb according to their contract.

## Test/build signals
Build requires LLC or ATALK selection through the Makefile. Runtime validation includes SAP open success, duplicate client rejection, descriptor demux, unknown frame drop, and clean unregister after `synchronize_net()`.
