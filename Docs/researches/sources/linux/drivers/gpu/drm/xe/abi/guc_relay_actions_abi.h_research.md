# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_relay_actions_abi.h

## Purpose
This header defines the VF/PF relay-message ABI layered on top of GuC relay communication. It covers version negotiation, runtime-register queries, and debug-only relay self-test messages.

## Important APIs/data structures
- `GUC_RELAY_VERSION_BASE_*` and `GUC_RELAY_VERSION_LATEST_*` define supported relay ABI version bounds.
- `GUC_RELAY_ACTION_VF2PF_HANDSHAKE` defines the mandatory version negotiation message.
- `GUC_RELAY_ACTION_VF2PF_QUERY_RUNTIME` defines paged retrieval of PF-owned runtime register offset/value tuples.
- `GUC_RELAY_ACTION_DEBUG_ONLY_START`, `GUC_RELAY_ACTION_DEBUG_ONLY_END`, and `GUC_RELAY_ACTION_VFXPF_TESTLOOP` reserve and describe debug relay actions.
- Per-message length and field macros define major/minor, limit/start, count/remaining, and tuple payload fields.

## Control flow
There is no executable code. VF relay clients first send the handshake relay action, then may issue query-runtime requests using a start index and optional limit. PF responses return tuple counts and remaining entries. Debug testloop actions exercise no-op, busy, retry, echo, and fail behavior in debug builds.

## Dependencies
It includes `abi/guc_relay_communication_abi.h`, which supplies generic relay message sizes and HXG field definitions.

## Integration points
SR-IOV VF/PF relay dispatchers use these action IDs inside the opaque relay payload forwarded by GuC. Runtime-register query code depends on the tuple layout and maximum count calculation.

## Risks
Handshake is the compatibility gate for all future relay actions, so changing its layout would break forward compatibility. Query responses are variable length and must respect the maximum count derived from relay payload size. Debug-only actions must not become production dependencies.

## Test/build signals
Build signals are relay dispatchers compiling with action IDs and field masks. Runtime signals include successful ABI handshake, complete query-runtime pagination with `REMAINING` reaching zero, and optional selftest coverage for busy/retry/echo/fail paths.
