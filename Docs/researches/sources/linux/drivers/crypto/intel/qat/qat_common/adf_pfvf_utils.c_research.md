# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_utils.c

## Purpose
Supplies shared PF/VF protocol utilities for CRC generation and conversion between abstract `pfvf_message` structures and raw CSR bitfields.

## Important APIs/Data Structures
Exports `adf_pfvf_crc_init`, `adf_pfvf_calc_blkmsg_crc`, `adf_pfvf_csr_msg_of`, and `adf_pfvf_message_of`.

## Control Flow
The CRC table is populated once with a fixed polynomial. Message-encoding helpers validate that type/data values fit their masks before packing them with the system-origin bit; decode helpers reverse the extraction and log invalid type-zero messages.

## Dependencies
Uses Linux CRC8 helpers and the field-format metadata described in `adf_pfvf_utils.h` and protocol constants from `adf_pfvf_msg.h`.

## Integration Points
Shared by both PF and VF low-level transport implementations to keep register-format handling identical on both sides.

## Risks
A wrong polynomial or field mask corrupts every message exchange. The encode path logs range violations but still relies on correct caller-supplied formats.

## Test/Build Signals
Correct compatibility negotiation and block-message transfers indirectly validate this helper layer.
