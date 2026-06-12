# Research: sources/linux/drivers/gpu/drm/display/drm_dp_mst_topology_internal.h

## Purpose
This small internal header exposes a limited set of DP MST sideband helpers that are intended only for selftests. It lets test code encode, decode, and print sideband request bodies without exposing broader MST topology internals to normal driver code. It is a narrow declaration boundary for functions implemented in `drm_dp_mst_topology.c`.

## Important APIs/Data Structures
- Forward declarations cover `struct drm_dp_sideband_msg_req_body`, `struct drm_dp_sideband_msg_tx`, and `struct drm_printer`.
- `drm_dp_encode_sideband_req()` serializes a structured sideband request into a raw transmit buffer.
- `drm_dp_decode_sideband_req()` decodes a raw transmit buffer back into a structured request body, allocating request-owned byte buffers for variable-length write/I2C payloads.
- `drm_dp_dump_sideband_msg_req_body()` formats a decoded request through a DRM printer with caller-provided indentation.
- The include guard is `_DRM_DP_MST_HELPER_INTERNAL_H_`.
- The header intentionally declares only request-body helpers, not sideband header CRC handling, topology manager operations, branch/port lifetime helpers, or payload management.

## Control Flow
The header has no executable control flow. It establishes the selftest-facing contract for the corresponding implementations in `drm_dp_mst_topology.c`. Test code includes this header, creates sideband request and TX objects from the public/private MST helper types, calls the encode/decode helpers, and can route the structured request to the dump helper for diagnostics.

The intended test flow is encode a specific `drm_dp_sideband_msg_req_body`, inspect or decode the `drm_dp_sideband_msg_tx` payload, optionally dump the decoded request through `drm_printer`, and free any decode-allocated variable payloads according to the request type.

## Dependencies
- The header intentionally avoids including other headers and uses forward declarations instead. Users must include the definitions for the MST sideband body/TX structures and `struct drm_printer` from the appropriate DRM headers before making meaningful calls.
- The functions are implemented in `drm_dp_mst_topology.c`, where they are exported with `EXPORT_SYMBOL_FOR_TESTS_ONLY`.

## Integration Points
- The primary integration point is MST protocol selftesting, especially tests that need access to sideband serialization internals without depending on static functions.
- `drm_dp_mst_topology.c` includes this header so the implementation and declaration stay synchronized.
- The dump helper integrates with DRM's `drm_printer` interface, making selftest/debug output compatible with the rest of DRM logging.

## Risks
- Because this header deliberately exposes internals for tests, expanding it can accidentally increase coupling between tests and implementation details that are not stable driver APIs.
- The decode helper can allocate memory for variable-length fields; tests using it must mirror the implementation's ownership expectations and free decoded buffers where required.
- The declarations must stay in lockstep with the definitions in `drm_dp_mst_topology.c`; signature drift would produce direct build failures.

## Test/Build Signals
- The file comment explicitly says these declarations are for DP MST functions only used in selftests.
- The paired implementation uses `EXPORT_SYMBOL_FOR_TESTS_ONLY`, which is a strong build-time signal that normal modules should not consume these helpers.
- There are no runtime tests in this header itself; useful signals come from successful compilation of MST selftests and from encode/decode round-trip behavior in those tests.
- Because the header has only forward declarations, missing includes at call sites show up as incomplete-type or prototype-use build failures rather than hidden transitive include dependencies.
