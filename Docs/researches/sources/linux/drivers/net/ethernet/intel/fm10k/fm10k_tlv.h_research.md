# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_tlv.h

## Purpose
Shared FM10K TLV protocol contract. The header defines the encoded dword header format, length/alignment macros, supported attribute types, schema and handler structures, convenience macros for typed attributes, TLV helper declarations, and the built-in test message schema.

## Important APIs/Data Structures
- Header field macros include `FM10K_TLV_ID_SHIFT`, `FM10K_TLV_FLAGS_MSG`, `FM10K_TLV_LEN_SHIFT`, `FM10K_TLV_DWORD_LEN`, and `FM10K_TLV_RESULTS_MAX`.
- `enum fm10k_tlv_type` describes null strings, MAC addresses, booleans, signed/unsigned integers, little-endian structs, and nested attributes.
- `struct fm10k_tlv_attr` maps attribute ID to type and length; `struct fm10k_msg_data` maps message ID to an attribute schema and callback.
- `FM10K_TLV_ATTR_*` and `FM10K_MSG_HANDLER` macros create schema and handler-table entries.
- Typed put/get macros wrap generic value helpers for u8/u16/u32/u64 and s8/s16/s32/s64 values.

## Control Flow
- This header drives parser behavior rather than executing it. Callers create messages by initializing the header, appending typed attributes, and dispatching received messages through `fm10k_tlv_msg_parse()`.
- Message handlers receive an array indexed by attribute ID where each present attribute points back into the parsed message buffer.
- `FM10K_TLV_MSG_ERROR_HANDLER` establishes the fallback handler entry expected at the end of message tables.

## Dependencies
- Forward-declares `struct fm10k_msg_data` and includes `fm10k_type.h` for hardware, mailbox, endian, and error-code types.
- Relies on Linux integer and Ethernet types pulled through FM10K type declarations.

## Integration Points
- Used by both PF and VF headers to define mailbox ABI schemas.
- Used by `fm10k_tlv.c` for implementation and by operation files for message construction.
- The test message IDs and attributes provide a common parser sanity check for mailbox paths.

## Risks
- Encoded length values are byte counts shifted into the high header bits; incorrect use of unshifted lengths can corrupt message walking.
- `FM10K_TLV_RESULTS_MAX` limits result indexing to 32 attributes, so new protocol IDs above that range require parser changes.
- Attribute definitions must remain sorted by ID for the current validation loop.
- The header guard closing comment names `_FM10K_MSG_H_`, which is cosmetic but can confuse manual audits.

## Test/Build Signals
- Compile signals include type-correct use of handler callbacks and typed get/put macro expansions.
- Runtime signals include successful parsing of PF/VF TLV messages and the TLV test message returning expected result status.
