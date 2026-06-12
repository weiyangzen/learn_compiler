# Research: sources/linux/include/net/netns/bpf.h

## Purpose
Defines per-network-namespace storage for BPF programs and links attached at namespace scope.

## Important APIs/Data Structures
`enum netns_bpf_attach_type` enumerates flow dissector and socket lookup attachment slots. `struct netns_bpf` stores RCU run arrays, direct program pointers, and link lists for each attach type.

## Control Flow
Attach paths update the program/link arrays and rebuild the RCU run array for a namespace. Packet or lookup paths read the run array for the relevant attach type.

## Dependencies
Depends on BPF program and program-array types, lists, RCU semantics, and the maximum attach type count.

## Integration Points
Embedded in `struct net` to support namespace-specific BPF flow dissectors and socket lookup programs.

## Risks
Run arrays are RCU protected while links/progs are updated by control paths; incorrect replacement can race readers. Array indexes must stay aligned with attach type enum values.

## Test/Build Signals
Runtime signals include successful attach/detach/query for namespace BPF programs and packet paths observing updated run arrays after RCU grace periods.
