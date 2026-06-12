# Research: sources/linux/net/bridge/netfilter/ebt_stp.c

## Purpose
This file implements the legacy ebtables `stp` match for Spanning Tree Protocol BPDUs. It matches BPDU type and fields in configuration BPDUs.

## Important APIs/data structures
The module registers `struct xt_match ebt_stp_mt_reg` and consumes `struct ebt_stp_info` plus nested `struct ebt_stp_config_info`. Local structures `stp_header` and `stp_config_pdu` describe the LLC/STP header and configuration BPDU body.

## Control flow
The matcher reads the STP LLC header, verifies the standard STP header bytes, optionally checks BPDU type, and for configuration BPDUs checks flags, root priority/address/cost, sender priority/address, port, message age, max age, hello time, and forward delay ranges. Validation requires at least one valid STP bit, rejects unknown inversion bits, and for non-nft compatibility requires the containing entry to match the STP multicast destination address.

## Dependencies
It depends on xtables, bridge ebtables, Ethernet address helpers, STP destination address constants, and UAPI `ebt_stp.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_STP` and is invoked by legacy ebtables or nft compatibility bridge rules that target STP frames.

## Risks
Only configuration BPDUs have the full field set; applying config masks to other BPDU types should not read absent payloads. The non-nft rule validation relies on destination MAC constraints to avoid broad matching. Truncated BPDUs must return false.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_STP`. Runtime tests should include STP destination constraints, BPDU type matching, each configuration field/range, inversion, non-config BPDUs, nft compatibility mode, and truncated headers.
