# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_communication_ctb_abi.h

## Purpose
This header defines the command transport buffer ABI used for Host-to-GuC and GuC-to-Host dword streams. It specifies the CTB descriptor layout, CTB message header fields, maximum message sizes, and the CTB-wrapped HXG message format.

## Important APIs/data structures
- `struct guc_ct_buffer_desc` contains `head`, `tail`, `status`, and reserved dwords, with a `static_assert` that the descriptor is exactly 64 bytes.
- `GUC_CTB_STATUS_*` defines descriptor status bits for overflow, underflow, mismatch, and disabled states.
- `GUC_CTB_MSG_0_FENCE`, `GUC_CTB_MSG_0_FORMAT`, and `GUC_CTB_MSG_0_NUM_DWORDS` define the CTB message header.
- `GUC_CTB_FORMAT_HXG`, `GUC_CTB_MAX_DWORDS`, and `GUC_CTB_HXG_MSG_*` define the only documented embedded format and its limits.

## Control flow
There is no runtime logic. Senders advance `tail` as they append CTB messages, receivers advance `head` as messages are consumed, and both sides interpret each message as a one-dword CTB header followed by an embedded HXG payload.

## Dependencies
The header includes `<linux/types.h>`, `<linux/build_bug.h>`, and `guc_messages_abi.h`. It depends on HXG message minimum lengths to define CTB HXG bounds.

## Integration points
GuC CT communication code uses this file to size ring buffers, build CTB headers, interpret status bits, and route embedded HXG actions. SR-IOV relay and other GuC action ABI headers derive their maximum payload sizes from `GUC_CTB_MAX_DWORDS`.

## Risks
Head and tail are dword offsets, not byte offsets. Misinterpreting `NUM_DWORDS` as including the CTB header or failing to honor `GUC_CTB_MAX_DWORDS` can desynchronize the channel. Descriptor status bits are shared memory ABI and should not be repurposed casually.

## Test/build signals
The `static_assert` catches descriptor size drift. Runtime signals include CTB traffic without overflow/underflow/mismatch status, matching CTB fences, and successful parsing of HXG messages at the advertised lengths.
