# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_messages_abi.h

## Purpose
This header defines the common HXG message format used by GuC MMIO and CTB transports.

## Important APIs/Data Structures
Macros define the first dword's origin, type, and auxiliary data fields, request/action fields, event fields, busy/retry/failure/response fields, and deprecated `INTEL_GUC_MSG_*` masks. `enum intel_guc_msg_type` preserves old request/response type names.

## Control Flow
No code executes in the header. Runtime send/receive code constructs requests, waits for busy/retry/failure/success response types, and extracts action-specific data through these masks.

## Dependencies
It relies on bit manipulation macros supplied by the kernel build environment.

## Integration Points
All GuC ABI action headers, MMIO send code, CTB framing, and G2H processing use these field definitions as their shared message grammar.

## Risks
Every GuC command depends on these masks. Any mismatch in origin or type interpretation can trigger protocol errors, retries, or false success/failure handling.

## Test/Build Signals
Build signal is successful compilation of GuC transport code. Runtime signals include correct request encoding, response decoding, retry handling, and protocol-error logs when firmware returns an unexpected type.
