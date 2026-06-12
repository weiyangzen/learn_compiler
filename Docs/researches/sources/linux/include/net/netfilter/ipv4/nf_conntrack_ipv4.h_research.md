# Research: sources/linux/include/net/netfilter/ipv4/nf_conntrack_ipv4.h

## Purpose
This header exposes IPv4-specific conntrack layer-4 protocol handlers.

## Important APIs and Data Structures
It declares external `nf_conntrack_l4proto` instances for TCP, UDP, ICMP, SCTP when enabled, and GRE when enabled.

## Control Flow
IPv4 conntrack setup code references these protocol descriptors to parse tuples, track packets, and handle protocol-specific timeouts or errors.

## Dependencies
It depends on `nf_conntrack_l4proto.h` and conditional SCTP/GRE configuration.

## Integration Points
The integration point is IPv4 conntrack protocol registration and dispatch.

## Risks
Missing config guards or descriptor signature changes can break IPv4 conntrack builds across protocol options.

## Test and Build Signals
Build signals are IPv4 conntrack builds with TCP/UDP/ICMP and optional SCTP/GRE. Runtime signals include packets being dispatched to the correct L4 tracker.
