# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_tlv.c

## Purpose
FM10K TLV message construction, validation, parsing, error handling, and self-test support. This file is the shared serializer/parser used by PF, VF, and mailbox code for typed attributes inside FM10K mailbox messages.

## Important APIs/Data Structures
- Exported builders/getters: `fm10k_tlv_msg_init`, `fm10k_tlv_attr_put_mac_vlan`, `fm10k_tlv_attr_get_mac_vlan`, `fm10k_tlv_attr_put_bool`, `fm10k_tlv_attr_put_value`, `fm10k_tlv_attr_get_value`, `fm10k_tlv_attr_put_le_struct`, and `fm10k_tlv_attr_get_le_struct`.
- Exported dispatcher: `fm10k_tlv_msg_parse()` validates the message header, parses attributes into a results array, and calls a `struct fm10k_msg_data` handler.
- Error and test entry points: `fm10k_tlv_msg_error`, `fm10k_tlv_msg_test_create`, and `fm10k_tlv_msg_test`.
- Internal helpers manage null strings, nested attributes, attribute length/type validation, and stream parsing.
- `fm10k_tlv_msg_test_attr` and static test constants cover every supported attribute kind.

## Control Flow
- Message creation starts with `fm10k_tlv_msg_init()`, then appends attributes at `FM10K_TLV_DWORD_LEN(*msg)` while increasing the encoded message length.
- Attribute getters first validate pointer and length expectations, then reconstruct scalar, MAC/VLAN, string, or little-endian struct payloads from dword storage.
- Receive parsing verifies the message flag, locates a matching handler by monotonically advancing through sorted `struct fm10k_msg_data`, falls back to the `FM10K_TLV_ERROR` handler, parses attributes according to that handler's schema, and invokes the callback.
- Attribute parsing initializes all result slots to NULL, walks encoded attributes by aligned length, validates known attributes, silently ignores unsupported-but-well-formed IDs reported as `FM10K_NOT_IMPLEMENTED`, and rejects malformed length accounting.
- The test path can generate flat and nested messages, parse them recursively, compare values to known constants, and send a result reply through the mailbox.

## Dependencies
- Includes `fm10k_tlv.h`, which supplies header layout macros, attribute types, test IDs, function declarations, and `struct fm10k_msg_data`.
- Uses `fm10k_type.h` through the header for error codes, `struct fm10k_hw`, `struct fm10k_mbx_info`, and Ethernet constants.
- Depends on Linux helpers such as `BIT`, endian conversion, `ETH_ALEN`, `ether_addr_equal`, `memcmp`, and `memset`.

## Integration Points
- PF and VF implementation files use these helpers to encode mailbox requests and parse mailbox responses.
- Mailbox code can pass received dword messages to `fm10k_tlv_msg_parse()` with PF- or VF-specific handler tables.
- The self-test handler depends on `mbx->ops.enqueue_tx` and stores result status in `mbx->test_result`.

## Risks
- Handler and attribute arrays must be sorted by ID because parser lookup advances linearly without backtracking.
- Message buffer bounds are not enforced locally; callers must provide sufficiently sized dword arrays for appended attributes.
- Some getters rely on caller-provided non-NULL result entries after schema validation; a handler using an optional attribute as mandatory can dereference NULL.
- Endian and alignment assumptions are explicit for MAC/VLAN and little-endian structs; changing payload shape without updating length validation will cause parse failures or corrupted fields.
- Nested attribute helpers are static and used by tests, but their length accounting is subtle because nested data is accumulated in the nested header before the parent message length is advanced.

## Test/Build Signals
- Build signal: exported TLV helpers must satisfy references from FM10K PF/VF code and any mailbox self-test code.
- Runtime test signal: `fm10k_tlv_msg_test_create()` followed by mailbox delivery to `fm10k_tlv_msg_test()` should return a result attribute with zero for valid generated combinations.
- Failure signals include `FM10K_ERR_PARAM` for malformed headers, invalid attribute lengths, invalid strings, and `FM10K_NOT_IMPLEMENTED` for unknown messages or too-large attribute IDs.
