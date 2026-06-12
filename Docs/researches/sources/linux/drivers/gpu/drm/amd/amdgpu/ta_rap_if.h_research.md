# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ta_rap_if.h

## Purpose
`ta_rap_if.h` defines the host/shared-memory ABI between the AMDGPU driver and the RAP trusted application. RAP appears to validate low-level platform or register state through PSP/TA messaging.

## Important APIs/Data Structures
The ABI uses `RSP_ID_MASK` and `RSP_ID(cmdId)` to mark responses. `enum ta_rap_status` defines success and error codes. `enum ta_rap_cmd` contains `INITIALIZE` and `VALIDATE_L0`. `enum ta_rap_validation_method` currently defines `METHOD_A`. The main payload is `struct ta_rap_shared_memory`, containing command ID, validation method, response ID, status, input union, output union, and reserved bytes.

## Control Flow
There is no executable control flow. A host fills `ta_rap_shared_memory.cmd_id`, optional `validation_method_id`, and `rap_in_message`, submits the buffer to the TA, then reads `resp_id`, `rap_status`, and `rap_out_message`.

## Dependencies
The header depends only on standard integer types provided by including code. Operationally it depends on PSP trusted application loading and a caller that understands the shared-memory command protocol.

## Integration Points
AMDGPU RAP support can include this header to allocate or map the shared memory buffer sent to PSP firmware. The output fields report validation progress: last subsection, total validations, valid count, last address, actual value, and expected value.

## Risks
This is an ABI header: changing enum values, field order, or reserved sizing can break firmware compatibility. Status value `TA_RAP_STATUS__ERROR_OPERATION_NOT_PERMISSABLE` contains a spelling error that should remain stable if firmware expects it. Input is mostly reserved, so host and TA must agree out-of-band on validation semantics.

## Test/Build Signals
Build validation is limited to structure visibility. Runtime validation requires TA initialize and validate commands returning `RSP_ID(cmd)` and meaningful `rap_status`/output counters.
