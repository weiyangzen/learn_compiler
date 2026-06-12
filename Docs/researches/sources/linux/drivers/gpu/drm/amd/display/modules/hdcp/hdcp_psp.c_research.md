# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.c

## Purpose
This file bridges the display HDCP module to AMD PSP trusted applications for display topology management, HDCP session lifecycle, cryptographic message processing, encryption control, and repeater validation.

## Important APIs/Data Structures
- Topology APIs: `mod_hdcp_add_display_to_topology()` and `mod_hdcp_remove_display_from_topology()` choose DTM v3 or v2 and fall back when supported.
- HDCP 1.x APIs create/destroy sessions, validate receiver R0'/BKSV, validate KSV list/V', enable link or DP stream encryption, and poll link maintenance.
- HDCP 2.x APIs create/destroy sessions, prepare AKE init, validate certificate/H'/L'/receiver ID list/stream ready, prepare EKS and stream management, and enable link or DP stream encryption.
- The file uses `struct ta_dtm_shared_memory`, `struct ta_hdcp_shared_memory`, and many TA command enums from `hdcp_psp.h`.

## Control Flow
Each public function locks the relevant PSP context mutex, clears shared memory, fills command-specific input, invokes `psp_dtm_invoke()` or `psp_hdcp_invoke()`, checks TA status, copies output messages into `hdcp->auth.msg`, mutates connection/display state, and unlocks. HDCP 2.x message helpers share `hdcp2_message_init()` to initialize process/prepare descriptors before each PSP command.

## Dependencies
The file includes `hdcp.h`, `amdgpu.h`, and `hdcp_psp.h`. It relies on PSP context initialization, shared-buffer layout, mutexes, display lookup helpers, HDCP mode helpers, and logging macros.

## Integration Points
This file provides the cryptographic and topology operations used by HDCP execution files. It also updates display encryption state for single-stream and MST links, sets revocation flags, stores session handles, and logs topology/encryption changes.

## Risks
Shared memory layouts must exactly match PSP TA expectations. Mutex coverage is required because all commands reuse per-context shared buffers. DTM v3 fallback to v2 can mask partial platform support. Several paths mutate display state after PSP results; incorrect state transitions can leave encryption or topology inconsistent.

## Test/Build Signals
Build signals include matching `hdcp_psp.h` command structures and PSP context definitions. Runtime validation should cover DTM v2/v3 add/remove, HDCP TA unavailable paths, HDCP 1.x and 2.x session lifecycle, revocation handling, MST stream encryption over multiple displays, and PSP command failure mapping.
