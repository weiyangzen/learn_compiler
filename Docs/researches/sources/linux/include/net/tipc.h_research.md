# Research: sources/linux/include/net/tipc.h

## Purpose
This header provides a minimal TIPC basic-header representation and an RPS key helper for distributing TIPC packets across receive CPUs.

## Important APIs/Data Structures
- `struct tipc_basic_hdr` contains four big-endian 32-bit header words.
- `KEEPALIVE_MSG_MASK` identifies link-protocol keepalive probe/probe-reply messages from header word 0.
- `tipc_hdr_rps_key()` returns a receive-packet-steering key.

## Control Flow
`tipc_hdr_rps_key()` converts header word 0 to host order, checks whether the packet is a keepalive message, and returns header word 3 as the source-node key for normal traffic. For keepalive probes and replies it generates a random key so these control messages spread across CPUs instead of all hashing to one source-node value.

## Dependencies
The file depends on Linux random bytes, endian conversion through `ntohl()`, branch prediction macros, and the TIPC header layout that stores source node identity in word 3.

## Integration Points
Network receive steering or flow hashing code can include this header to choose an RPS key for TIPC frames. It is tied to TIPC link-protocol keepalive behavior and to the receive-side CPU distribution policy.

## Risks
The mask is a layout constant; if TIPC header encoding changes, keepalive classification can become wrong. Randomized keepalive keys improve CPU spreading but reduce flow affinity for those messages. Callers must only pass a buffer that really contains the four-word basic TIPC header.

## Test/Build Signals
Build signal is successful inclusion where TIPC RPS keys are computed. Runtime tests should verify normal packets hash by source node, keepalive packets receive nonconstant keys, and malformed/short packet paths do not call the helper before header availability is established.
