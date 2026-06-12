# Research: sources/linux/drivers/net/ethernet/cisco/enic/rq_enet_desc.h

## Purpose
This header defines the 16-byte ENIC Ethernet receive queue descriptor wire format and encode/decode helpers.

## Important APIs/Data Structures
- `struct rq_enet_desc` contains DMA address, packed length/type, and reserved bytes.
- `enum rq_enet_type_types` distinguishes only-SOP and non-SOP receive buffer descriptor roles.
- `rq_enet_desc_enc()` and `rq_enet_desc_dec()` pack/unpack little-endian address, length, and type fields.

## Control Flow
Callers encode descriptors before posting receive buffers to hardware. Decode is available for diagnostics or tests but the normal RX path primarily consumes completion descriptors.

## Dependencies
Uses Linux endian integer types and expects descriptor consumers to supply DMA addresses already ORed with any required target bits.

## Integration Points
`enic_queue_rq_desc()` uses this header to populate RQ descriptors from page-pool buffers. `vnic_rq` owns ring placement and posted-index updates.

## Risks
The length field is only 14 bits and type is packed above it. Oversized lengths or invalid type values are masked, so callers must validate buffer sizes before encoding.

## Test/Build Signals
Compile-time inclusion in ENIC receive code validates layout. Runtime RX success and descriptor DMA correctness are the practical signals.
