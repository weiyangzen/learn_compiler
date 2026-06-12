# Research: sources/linux/net/ipv4/netfilter/nf_nat_snmp_basic_main.c

## Purpose
This file implements the basic SNMP NAT application layer gateway for IPv4. It scans SNMPv1/SNMPv2 UDP payloads at ASN.1/BER level and rewrites embedded IPv4 address values so application-layer addresses match the address translation already applied at IP level.

## Important APIs and data structures
- `struct snmp_ctx` carries parser state: payload start, UDP checksum pointer, source address to replace, and replacement address.
- `snmp_version()` and `snmp_helper()` are callbacks referenced by the generated ASN.1 decoder declared in `nf_nat_snmp_basic.asn1.h`.
- `fast_csum()` updates UDP checksum incrementally after an embedded address rewrite.
- `snmp_translate()` chooses the address pair from conntrack tuples and invokes `asn1_ber_decoder()`.
- `help()` is the conntrack helper callback registered for SNMP trap traffic.
- `snmp_trap_helper` is an `nf_conntrack_helper` for UDP source port 162 and helper name `snmp_trap`.

## Control flow
Module initialization publishes `help` through `nf_nat_snmp_hook` and registers `snmp_trap_helper`. During packet handling, `help()` filters to directions that can carry SNMP replies or originating traps, skips non-NATted connections, validates UDP length against skb length, ensures the skb is writable, and serializes parsing with `snmp_lock`. `snmp_translate()` computes the original and translated IPv4 address for the current conntrack direction, then decodes the UDP payload. The ASN.1 callbacks reject unsupported SNMP versions, identify four-byte address values matching `ctx.from`, update checksums when present, and replace the value with `ctx.to`.

## Dependencies
The file depends on IPv4/UDP headers, checksum helpers, Netfilter NAT, conntrack helper registration, conntrack expectations, SNMP conntrack declarations, and the generated ASN.1 decoder table. It relies on conntrack tuple state and `IPS_NAT_MASK` to identify translated flows.

## Integration points
The RCU global `nf_nat_snmp_hook` allows the SNMP conntrack logic to call into this NAT translator. The registered helper named `snmp_trap` binds to AF_INET UDP trap traffic on port 162, with an expectation policy that creates no related expectations.

## Risks
The parser is intentionally simple and only supports SNMPv1/v2 BER patterns; unsupported versions or malformed BER cause packet drops. The global spinlock serializes all translation, limiting parallelism under heavy SNMP traffic. Correct checksum adjustment depends on payload alignment. The helper rewrites any tagged four-byte address matching the tuple-derived source address, which is simple but not MIB-aware.

## Test and build signals
Build signals include successful compilation with the generated ASN.1 header and conntrack/NAT helper infrastructure. Runtime checks should exercise NATted SNMP replies and traps, malformed UDP length drops, parser failure logs, checksum-correct rewritten UDP packets, unsupported SNMP version rejection, and module load/unload cleanup of `nf_nat_snmp_hook` and `snmp_trap_helper`.
