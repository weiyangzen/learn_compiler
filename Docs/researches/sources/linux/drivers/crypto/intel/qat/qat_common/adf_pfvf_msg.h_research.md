# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_msg.h

## Purpose
Defines the PF/VF message protocol: CSR-level bit layout, message types, compatibility versions, block-message framing, and capability/ring-map payload formats across Gen2 and Gen4+ devices.

## Important APIs/Data Structures
The main data structures are `struct pfvf_message`, `struct pfvf_blkmsg_header`, capability payload structs, and ring-to-service payload structs. Enums cover PF2VF/VF2PF message types, compatibility responses, block-message subtypes, and ring-reset results.

## Control Flow
No executable logic here. Runtime code uses these constants to encode/decode register messages, negotiate compatibility, and fetch block messages byte-by-byte or via CRC validation.

## Dependencies
Depends on `<linux/bits.h>` for bit masks and on users in both PF and VF protocol implementations.

## Integration Points
Shared contract header for `adf_pfvf_*` PF and VF protocol/message files and for low-level PFVF CSR format utilities.

## Risks
Protocol drift is the central risk. Because PF and VF may run different versions, wrong bit assignments or payload sizes will fail interoperability in subtle ways.

## Test/Build Signals
Compatibility negotiation success, correct block-message transfers, and ring-reset responses are the practical runtime signals.
