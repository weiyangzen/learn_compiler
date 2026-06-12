# Research: sources/linux/drivers/firewire/phy-packet-definitions.h

## Purpose
This header defines bitfield helpers for IEEE 1394 PHY packets, especially PHY config packets and self-ID packet sequences. It also provides helpers to enumerate self-ID sequences and access per-port status fields across zero and extended self-ID quadlets.

## Important APIs/Data Structures
The common helper pair is `phy_packet_get_packet_identifier()` and `phy_packet_set_packet_identifier()`. PHY config helpers access root ID, force-root-node, gap-count optimization, and gap count. Self-ID helpers access PHY ID, extended flag, link active, gap count, speed code, contender, power class, initiated reset, more-packets, extended sequence number, and port statuses. `struct self_id_sequence_enumerator` tracks a cursor and remaining quadlet count for walking variable-length self-ID sequences. `enum phy_packet_self_id_port_status` defines none, not-connected, parent, and child status values.

## Control Flow
Most helpers are pure mask/shift getters and setters. `self_id_sequence_enumerator_next()` is the main control-flow function: it returns `-ENODATA` if no data remains, starts with one self-ID quadlet, follows `more_packets`, enforces the maximum sequence length, verifies that each continuation is an extended self-ID with the expected sequence number, advances the cursor, and returns the sequence pointer plus quadlet count. Port helpers translate a port index into the proper quadlet index and bit shift.

## Dependencies
The header assumes Linux-style integer, boolean, and `ERR_PTR()`/errno availability from the including source. It is included by `ohci.c` and `packet-serdes-test.c`.

## Integration Points
`ohci.c` uses self-ID helpers when validating and reconstructing self-ID data, especially for TI SLLZ059 local PHY errata handling and port-status insertion. `packet-serdes-test.c` validates representative self-ID and PHY config packets. Higher-level topology code can consume self-ID sequences after OHCI has copied them into the FireWire core.

## Risks
`phy_packet_self_id_extended_set_sequence()` appears to shift `sequence` by `SELF_ID_EXTENDED_SHIFT` rather than `SELF_ID_EXTENDED_SEQUENCE_SHIFT`, while masking with `SELF_ID_EXTENDED_SEQUENCE_MASK`; nonzero sequence serialization is therefore suspect. Setter helpers generally truncate without validating value ranges. `self_id_sequence_enumerator_next()` returns encoded error pointers, so callers must check with `IS_ERR()` before dereferencing. Port status helpers silently return or write nothing for out-of-range indexes, which is convenient but can hide malformed input.

## Test/Build Signals
Direct coverage is provided by `packet-serdes-test.c` for several self-ID and PHY config examples, but current tests do not catch the nonzero extended sequence setter risk. Runtime signals include correct OHCI self-ID reconstruction, topology enumeration, and bus reset handling. Build signals are successful inclusion from OHCI and KUnit code.
