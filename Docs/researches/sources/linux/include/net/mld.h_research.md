# Research: sources/linux/include/net/mld.h

## Purpose
This header defines Multicast Listener Discovery v1/v2 packet layouts and helper macros for MLDv2 timing encodings.

## Important APIs and Data Structures
It provides `struct mld_msg`, `struct mld2_grec`, `struct mld2_report`, and `struct mld2_query`, plus field aliases into embedded ICMPv6 headers. Macros extract mantissa/exponent fields for maximum response code and QQIC, and `mldv2_mrc()` converts the encoded response code into jiffies-like timing units. Queue-size constants bound pending MLD packets.

## Control Flow
MLD input code parses ICMPv6 query/report packets using these layouts, expands floating-style MLDv2 timing fields, and iterates group records in reports or source lists in queries.

## Dependencies
It depends on IPv6/ICMPv6 header definitions, endian-safe fields, and kernel timing constants such as `HZ`.

## Integration Points
The header integrates IPv6 multicast membership management with raw packet parsing and timer scheduling.

## Risks
Malformed packets can advertise lengths inconsistent with source counts. Consumers must validate skb length before accessing variable arrays, and timing conversion must preserve compatibility for MLDv1 and MLDv2 encodings.

## Test and Build Signals
Build signals are IPv6 multicast code compiling. Runtime signals include correct handling of MLDv1 compatibility max-delay values, MLDv2 query intervals, group records, and bounded queued reports.
