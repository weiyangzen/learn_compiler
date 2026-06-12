# Research: sources/linux/drivers/net/ethernet/sfc/mae_counter_format.h

## Purpose
Defines the packet format for version 2 EF100 Match-Action Engine counter packets received through the RX packetiser path.

## Important APIs/data structures
- `ER_RX_SL_PACKETISER_HEADER_WORD_*` constants describe the 160-bit counter packet header.
- Header fields include version, identifier, header offset, payload offset, packet index, count, and reserved regions.
- Identifier values distinguish action-rule, conntrack, and outer-rule counter records.
- `ER_RX_SL_PACKETISER_PAYLOAD_WORD_*` constants describe the 128-bit payload containing counter index, packet count, and byte count.
- Packet and byte counts are 48-bit fields with byte offsets and bit positions.

## Control flow
The header has no executable flow. Consumers parse RX counter packets by validating the header version and offsets, reading the identifier/count/index metadata, then iterating payload words to extract counter IDs and 48-bit packet/byte totals.

## Dependencies
- No external includes are required.
- Intended consumers need bitfield extraction helpers compatible with the listed LBN/WIDTH/OFFSET/SIZE constants.

## Integration points
- MAE counter streaming started by `efx_mae_start_counters()` produces packets matching this format.
- TC counter update paths can map action-rule, conntrack, and outer-rule identifiers to their counter state.

## Risks
- The format is versioned and fixed at value 2; parsers must reject unsupported versions to avoid miscounting.
- 48-bit counters require careful extraction and widening to avoid truncation.
- Header and payload offsets are explicit fields, so consumers should not assume contiguous default layout without validation.

## Test/build signals
- Build coverage comes from counter parsing code including the header.
- Functional tests should feed representative AR/CT/OR counter packets and verify counter index, packet count, byte count, and generation handling.
