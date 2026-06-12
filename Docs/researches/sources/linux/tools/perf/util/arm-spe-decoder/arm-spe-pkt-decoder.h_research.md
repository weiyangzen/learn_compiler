# Research: sources/linux/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.h

## Purpose
This header defines the low-level Arm SPE packet format used by the packet decoder and record decoder. It names packet types, return codes, maximum sizes, header masks, packet indexes, event bits, operation-class predicates, and helper macros for extracting address and operation payload fields.

## Important APIs/data structures
The core structure is `struct arm_spe_pkt`, containing packet type, index, and payload. `enum arm_spe_pkt_type` defines packet categories. `enum arm_spe_events` defines event bit positions. Public functions are `arm_spe_pkt_name()`, `arm_spe_get_packet()`, and `arm_spe_pkt_desc()`. Macros such as `SPE_HDR_SHORT_INDEX`, `SPE_HDR_EXTENDED_INDEX`, `SPE_ADDR_PKT_GET_EL`, `SPE_OP_PKT_LDST_SUBCLASS_*`, and `SPE_OP_PKG_SVE_EVL` encode packet interpretation.

## Control flow
The header has no executable control flow. It provides constants and predicates used by `arm-spe-pkt-decoder.c` to classify raw bytes and by `arm-spe-decoder.c` to translate packet indexes and payload bits into records.

## Dependencies
It includes Linux bitfield helpers and standard size/integer headers. Macros use `GENMASK_ULL`, `BIT`, `BIT_ULL`, and `FIELD_GET`.

## Integration points
This is the shared contract between Arm SPE packet parsing, packet description, semantic record decoding, and any external consumer that needs to inspect packet indexes or event bits directly. `arm-spe-decoder.h` builds higher-level event and operation masks on top of these definitions.

## Risks
Because most format logic is macro-based, incorrect masks or newly added architecture encodings can cause silent misclassification in multiple files. Some operation subclass predicates overlap conceptually and must be checked in the intended order by callers. Return code values are negative small integers and must not be confused with standard errno without translation.

## Test/build signals
Build coverage should compile all users of the macros. Packet decoder tests should validate each mask and predicate against known SPE byte encodings, including short and extended headers, SVE/SME effective length calculations, address EL/NS extraction, counter indexes, and all currently defined event bits.
