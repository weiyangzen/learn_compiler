# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_ctb_abi.h

## Purpose
This header defines the GuC command transport buffer ABI for circular-buffer communication between host and GuC.

## Important APIs/Data Structures
`struct guc_ct_buffer_desc` defines 64-byte descriptor state with `head`, `tail`, `status`, and reserved fields. Macros define CTB status bits, message header length, maximum length, fence, format, reserved, and dword-count fields. `GUC_CTB_FORMAT_HXG` marks embedded HXG messages.

## Control Flow
The header documents producer/consumer ownership: sender updates tail, receiver updates head, and each CTB message begins with a dword header followed by optional payload. Actual enqueue/dequeue logic lives in transport implementation files.

## Dependencies
It includes Linux types/build assertions and `guc_messages_abi.h` for embedded HXG message semantics.

## Integration Points
GuC CT initialization, self configuration, H2G command sending, and G2H event processing use these descriptor and message formats to share buffers with firmware.

## Risks
Head/tail mismatch, overflow, underflow, or invalid message length can desynchronize host and firmware. Descriptor size is ABI-fixed and protected by `static_assert`.

## Test/Build Signals
Build signal is the 64-byte descriptor assertion and successful CT users. Runtime signals include clean descriptor status, advancing head/tail pointers, and valid HXG messages inside CTB frames.
