# Research: sources/linux/net/nfc/llcp.h

## Purpose

`llcp.h` is the private NFC LLCP header. It defines LLCP socket states, protocol constants, local device state, per-socket state, UI-frame control-block storage, PDU/TLV constants, and prototypes shared by LLCP core, command, and socket files.

## Important APIs and Data Structures

- `enum llcp_state` defines connected, connecting, closed, bound, and listen socket states.
- `struct nfc_llcp_local` stores per-NFC-device LLCP link state, timers, tx/rx work, local/remote link parameters, SAP allocation bitmaps/counters, SDP request tracking, and socket lists.
- `struct nfc_llcp_sock` extends `struct sock` with LLCP addressing, service name, link parameters, sequence variables, queues, and accept-queue linkage.
- `struct nfc_llcp_sdp_tlv` represents pending SDP request/response TLVs.
- Constants define MIU/RW/LTO limits, SAP ranges, PDU types, TLV types, well-known services, and DM reason codes.

## Control Flow

The header organizes LLCP into three layers: socket operations allocate and bind `nfc_llcp_sock`; command helpers build TLVs and PDUs; core code maintains `nfc_llcp_local`, routes incoming PDUs, schedules transmit/receive work, and manages MAC link up/down.

## Dependencies

The header relies on Linux networking socket types, sk_buffs, hlist/list primitives, krefs, timers, workqueues, atomics, NFC device definitions, and LLCP sockaddr constants from surrounding NFC headers.

## Integration Points

It is included by `llcp_core.c`, `llcp_commands.c`, and `llcp_sock.c`. The prototypes define the private contract for socket registration, SAP allocation, service discovery, frame queueing, raw socket mirroring, and receive callbacks from NFC data exchange.

## Risks

State is shared across socket locks, rwlocks, mutexes, timers, and workqueues; callers must obey each function's locking expectations. SAP constants define array and bitmap ranges, so off-by-one errors can corrupt service allocation. The UI skb control block consumes `skb->cb` space and must not conflict with other users in the receive path.

## Test and Build Signals

Build signals include consistent prototypes across LLCP C files. Runtime signals include successful LLCP socket creation/bind/connect, SAP allocation/release, SDP request timeout handling, raw socket receive mirroring, and correct PDU/TLV parsing with negotiated remote parameters.
