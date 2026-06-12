# Research: sources/linux/include/linux/ceph/msgr.h

## Purpose
Defines Ceph messenger wire constants and packed structures: banners, msgr2 feature negotiation, entity names/addresses, connection negotiation records, message headers, priorities, and footers.

## Important APIs/Data Structures
- Banners: `CEPH_BANNER`, `CEPH_BANNER_V2`, and length constants.
- `DEFINE_MSGR2_FEATURE()` and `HAVE_MSGR2_FEATURE()` mirror feature-mask negotiation for messenger v2.
- `ceph_seq_t` and `ceph_seq_cmp()` support rollover-safe sequence comparison.
- `ceph_entity_name`, `ceph_entity_addr`, and `ceph_entity_inst` identify peers.
- `ceph_msg_connect` and `ceph_msg_connect_reply` carry connection negotiation.
- `ceph_msg_header_old`, `ceph_msg_header`, `ceph_msg_header2`, and footer structs define on-wire message framing.

## Control Flow
Messenger code sends a banner, negotiates protocol/features/auth with connect structs, then sends message headers/front/middle/data/footers and control tags. Sequence and ack fields maintain ordered lossless delivery.

## Dependencies
Uses kernel fixed-width endian types and socket address storage. Runtime encode/decode helpers in `decode.h` handle address variants.

## Integration Points
`messenger.h` uses these packed records for its v1/v2 state machines. `rados.h` and `ceph_fs.h` include this header for shared entity and message definitions.

## Risks
All packed layouts are wire ABI. Changing field size/order breaks peer compatibility. `ceph_seq_cmp()` assumes 32-bit rollover semantics. Address comparison ignores type intentionally, so callers must decide whether type matters separately.

## Test/Build Signals
Build signals are struct/constant mismatches in messenger users. Runtime signals include banner negotiation failures, protocol-version rejection tags, bad feature replies, CRC/footer mismatches, and sequence/ack ordering errors.
