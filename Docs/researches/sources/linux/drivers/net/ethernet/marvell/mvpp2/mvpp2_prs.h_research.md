# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_prs.h

## Purpose

This header defines the Marvell PPv2 parser programming contract shared by parser implementation and the rest of the MVPP2 driver. It captures TCAM/SRAM dimensions, fixed parser entry IDs, reserved dynamic ranges, lookup-stage IDs, result-info bit assignments, additional-info bits, parser shadow metadata, and exported parser management APIs.

## Important APIs and Data Structures

- `struct mvpp2_prs_entry` is the software representation of one parser row: an index plus six TCAM words and four SRAM words.
- `struct mvpp2_prs_shadow` is the software mirror used to search and classify parser rows without scanning raw hardware blindly.
- `enum mvpp2_prs_lookup` defines parser stages: MH, MAC, DSA, VLAN, VID, L2, PPPoE, IPv4, IPv6, and flows.
- `enum mvpp2_prs_udf` classifies how shadow entries use parser UDF offsets.
- `MVPP2_PE_*` constants partition the 256 TCAM/SRAM rows into fixed defaults, MAC-filter ranges, VLAN-filter ranges, and free dynamic rows.
- `MVPP2_PRS_RI_*` constants define result-info bits for MAC match, DSA, VLAN state, CPU code, L2/L3 cast, PPPoE, L3/L4 protocol, fragmentation, special UDF flags, and drop.
- Exported APIs include default init, hardware entry readback, TCAM byte/port-map read helpers, MAC DA acceptance, tag mode, flow programming, VID filtering, promiscuous mode, MAC cleanup, MAC address update, and hit counters.

## Control Flow

This header does not execute control flow directly, but it defines how `mvpp2_prs.c` encodes parser transitions. TCAM fields match lookup ID, port map, AI bits, and up to eight bytes of packet data. SRAM fields update result info, shift offsets, UDF offsets, next lookup ID, and lookup-done or flow-generation bits. Fixed entry IDs near the end of the table are used by default fallback paths, while lower/middle ranges are allocated for dynamic rules.

## Dependencies

The header includes Linux kernel, netdevice, and platform device headers and depends on `mvpp2.h` for core MVPP2 structures and bit/register helper macros such as `MVPP2_BIT_TO_WORD`. It is consumed by `mvpp2_prs.c` and by other MVPP2 driver files that need parser operations.

## Integration Points

Any MVPP2 subsystem that adds or removes packet classification state goes through this header's prototypes. The fixed constants are also a compatibility boundary with hardware parser layout: changing them affects all parser programming and hardware table interpretation.

## Risks

Most values are hardware encodings rather than ordinary software constants. Incorrect masks, bit offsets, entry IDs, or lookup IDs can silently misclassify packets, drop traffic, or make later parser entries unreachable. The TCAM ranges assume a limited number of ports and fixed per-port MAC/VID filter budgets, so feature changes that increase ports or filters must revisit range math. The public prototypes expose raw parser entry read helpers, so callers need to respect locking rules enforced in the implementation.

## Test and Build Signals

Build signals are compile-time consistency with `mvpp2_prs.c` and other MVPP2 code. Runtime signals are indirect: parser default initialization succeeds, MAC/VLAN/tag-mode operations fit inside defined ranges, and packet classification results match expected result-info flags.
