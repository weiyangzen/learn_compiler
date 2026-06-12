# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.c

## Purpose

`intel_hdcp_gsc_message.c` implements the HDCP 2.2 firmware-operation backend for platforms that use GSC instead of the legacy MEI HDCP component. It adapts the common `i915_hdcp_ops` interface expected by `intel_hdcp.c` into wired HDCP command packets sent through the parent GSC transport.

## Important APIs and Data Structures

- `intel_hdcp_gsc_init()` allocates a GSC context and an `i915_hdcp_arbiter`, then installs `gsc_hdcp_ops` into `display->hdcp.arbiter`.
- `intel_hdcp_gsc_fini()` frees the GSC context and arbiter and clears display HDCP pointers.
- `gsc_hdcp_ops` implements the firmware API callbacks used by HDCP 2.2 authentication: session initiation, receiver certificate verification, H prime and L prime verification, pairing storage, locality check, session key generation, repeater topology validation, M prime verification, port authentication enable, and session close.
- Each command function builds a `wired_cmd_*_in` request and checks a `wired_cmd_*_out` response from the firmware.
- `struct hdcp_port_data` supplies integrated port type, physical DDI, transcoder, protocol, stream list, stream count, and sequence metadata.

## Control Flow

HDCP 2.2 common code calls into `display->hdcp.arbiter->ops`. For GSC platforms, those calls arrive at this file. Each operation validates input pointers, converts the generic `struct device *` back to `struct intel_display`, obtains `display->hdcp.gsc_context`, fills the firmware command header with `HDCP_API_VERSION`, command id, success status, and command buffer length, copies command-specific HDCP message data, then calls `intel_parent_hdcp_gsc_msg_send()`.

On response, the function checks transport errors first and firmware status second. Successful commands populate HDCP protocol messages for the sink, such as `AKE_INIT`, stored/no-stored KM, `LC_INIT`, `SKE_SEND_EKS`, repeater ACK, and stream-auth verification. `intel_hdcp_gsc_verify_mprime()` is the only variable-size command builder; it uses `struct_size()` for `data->k` streams and allocates a temporary request.

Initialization flow is direct: allocate arbiter, lock `display->hdcp.hdcp_mutex`, allocate parent GSC context, assign `hdcp_dev`, ops, and context, then unlock. Finalization frees the parent context and arbiter.

## Dependencies

This file depends on `<drm/intel/i915_hdcp_interface.h>` for HDCP firmware command structures, constants, and `i915_hdcp_ops`. It depends on `intel_parent.h` for `intel_parent_hdcp_gsc_context_alloc()`, `intel_parent_hdcp_gsc_context_free()`, and `intel_parent_hdcp_gsc_msg_send()`. It uses `intel_display_core.h` and `intel_display_types.h` to access display state and debug logging.

## Integration Points

The sole consumer is the HDCP component setup path in `intel_hdcp.c`, which calls `intel_hdcp_gsc_init()` when `USE_HDCP_GSC(display)` is true and later calls `intel_hdcp_gsc_fini()`. The initialized arbiter is indistinguishable from the MEI-backed arbiter to the common HDCP 2.2 state machine. The transport integration point is the parent display/GSC proxy, not direct hardware registers.

## Risks

The implementation is sensitive to exact firmware structure layout, command ids, `buffer_len` values, and byte-order fields. Any mismatch can produce firmware `-EIO` failures even if the HDCP state machine is correct. Pointer validation catches null arguments, but `gsc_context` validity relies on initialization ordering. `intel_hdcp_gsc_fini()` does not take the HDCP mutex in this file, so callers must ensure teardown ordering prevents concurrent use. Variable-size stream requests must guard overflow and allocation failure; this file uses `struct_size()` and `SIZE_MAX` checks for that path.

## Test and Build Signals

Build signals include availability of the wired command structs and `intel_parent` GSC helpers. Runtime signals include successful `intel_hdcp_gsc_init()`, no transport errors from `intel_parent_hdcp_gsc_msg_send()`, firmware status equal to `FW_HDCP_STATUS_SUCCESS`, and successful HDCP 2.2 authentication on GSC platforms. Repeater testing should exercise `WIRED_VERIFY_REPEATER` and `WIRED_REPEATER_AUTH_STREAM_REQ`, including multiple stream entries.
