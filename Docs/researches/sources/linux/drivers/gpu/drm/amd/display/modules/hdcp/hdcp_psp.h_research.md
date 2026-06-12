# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.h

## Purpose
This header defines the PSP trusted-application ABI used by the HDCP module. It mirrors DTM and HDCP command IDs, statuses, message IDs, maximum sizes, and shared-memory input/output structures.

## Important APIs/Data Structures
- DTM definitions include topology update v2/v3 commands, ASSR enable, display topology fields, encoder/output type enums, and `struct ta_dtm_shared_memory`.
- HDCP definitions include command IDs for session lifecycle, authentication, encryption, SRM, and stream encryption.
- HDCP 2.x message IDs and size enums define AKE, LC, SKE, repeater, and DP content stream type message contracts.
- `struct ta_hdcp_shared_memory` contains command ID, TA status, and command input/output unions.

## Control Flow
The header has no executable flow. It is a data contract consumed by PSP command setup code in `hdcp_psp.c`, where callers fill the input union, invoke a PSP command, then inspect status and output union fields.

## Dependencies
The header references PSP and amdgpu types such as `struct psp_context`, `struct amdgpu_firmware_info`, and `struct psp_gfx_cmd_resp`. It exposes `psp_cmd_submit_buf()` and relies on kernel integer types.

## Integration Points
`hdcp_psp.c` uses these structures directly when writing PSP shared memory. Any firmware-side TA change must be reflected here for the display driver to send compatible commands.

## Risks
This is an ABI boundary: enum values, buffer sizes, and struct layouts must remain synchronized with PSP firmware. The fixed SRM maximum size and HDCP 2.x TX/RX buffer maximum calculations constrain message handling. Incorrect max-size constants can cause truncation or shared memory corruption.

## Test/Build Signals
Build catches many field-name mismatches with `hdcp_psp.c`. Runtime signals are PSP command success statuses, correct session handles, valid generated transmitter messages, and absence of TA invalid-parameter errors.
