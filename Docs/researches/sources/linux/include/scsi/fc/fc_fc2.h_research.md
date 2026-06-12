# Research: sources/linux/include/scsi/fc/fc_fc2.h

## Purpose
`fc_fc2.h` defines Fibre Channel FC-2 exchange and sequence status block wire layouts and associated status bit masks.

## Important APIs/Data Structures
`struct fc_ssb` represents a Sequence Status Block with sequence ID, sequence count range, status flags, error sequence count, frame header fields, and responder exchange ID. `FC_SSB_SIZE` records the expected 17-byte layout.

`struct fc_esb` represents an Exchange Status Block with CS_CTL, OX_ID, RX_ID, originator/responder fabric IDs, exchange status flags, service parameters, and sequence status bytes. `FC_ESB_SIZE` records the expected size. Macros define SSB flags such as responder, active, abnormal, request condition, ABTS, retransmit, timeout, P_RJT, class, and ACK. ESB flags describe responder, sequence initiative, complete/abnormal state, recovery qualifier, error policy, invalid IDs, and priority/preemption.

## Control Flow
FC exchange-management code fills or parses these status blocks when reporting sequence/exchange state. Consumers interpret the bit masks to decide whether recovery, retransmission, abort, or completion handling is required.

## Dependencies
The header uses kernel endian types and a local `PACKED` macro to preserve wire layout. It depends on FC-FS definitions conceptually but does not include other FC headers directly.

## Integration Points
Libfc exchange manager and recovery code can use these structures alongside `struct fc_seq` and `struct fc_exch` from `libfc.h`. The status fields map to FC-2 protocol state used in REC/SRR/ABTS handling.

## Risks
The structures are unaligned and packed wire layouts. Access without endian conversion or assumptions about natural alignment can be incorrect on some architectures. Status flag overlap must be interpreted with the correct field and FC standard revision.

## Test/Build Signals
Build signals include structure-size assertions in consumers using `FC_SSB_SIZE` and `FC_ESB_SIZE`. Runtime signals include correct exchange recovery behavior, proper abort/retransmission handling, and no unaligned access faults.
