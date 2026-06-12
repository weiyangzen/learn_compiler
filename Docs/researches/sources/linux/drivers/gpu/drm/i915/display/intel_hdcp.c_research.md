# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdcp.c

## Purpose

`intel_hdcp.c` implements the shared i915 display HDCP state machine for HDCP 1.4 and HDCP 2.2. It handles connector content-protection property transitions, HDCP key loading, hardware authentication/encryption registers, repeater validation, link integrity checks, debugfs reporting, and binding to the HDCP firmware arbiter used by HDCP 2.2. Bus-specific receiver communication is delegated through `struct intel_hdcp_shim`, so this file can drive HDMI, DP SST, and DP MST with mostly common authentication logic.

## Important APIs and Data Structures

- `intel_hdcp_init()` attaches the DRM content protection property, initializes connector HDCP state, work items, wait queues, and HDCP 2.2 port data when supported.
- `intel_hdcp_enable()`, `intel_hdcp_disable()`, and `intel_hdcp_update_pipe()` are the main modeset/runtime entry points that enable, disable, or re-authenticate HDCP according to connector state.
- `intel_hdcp_atomic_check()` adjusts atomic state so modesets or HDCP content-type changes cause the right property and mode-change behavior.
- `intel_hdcp_handle_cp_irq()` wakes HDCP waiters and schedules immediate link checking after CP IRQs.
- `intel_hdcp_component_init()` and `intel_hdcp_component_fini()` register either the legacy MEI component or the newer GSC path for HDCP 2.2 firmware operations.
- `struct intel_hdcp` stores per-connector protection state such as `value`, `content_type`, `hdcp_encrypted`, `hdcp2_encrypted`, `is_repeater`, pairing state, sequence numbers, transcoders, mutexes, work items, and shim pointer.
- `struct hdcp_port_data` under `dig_port->hdcp.port_data` carries firmware-facing port identity, protocol, stream list, stream count, sequence number, and stream type information.
- `struct intel_hdcp_shim` supplies bus-specific receiver I/O, signalling, stream encryption, capability, and HDCP 2.2 message hooks.

## Control Flow

Initialization starts with `intel_hdcp_init()`, which optionally calls `intel_hdcp2_init()` if the platform supports HDCP 2.2, attaches the connector content-protection property, stores the shim, and initializes delayed link-check and property-update work. HDCP 2.2 firmware availability is set up globally through `intel_hdcp_component_init()`, choosing GSC on display version 14 and newer and MEI component binding on older supported platforms.

Enable flow begins in `intel_hdcp_enable()` or `intel_hdcp_update_pipe()`, then `_intel_hdcp_enable()` locks the connector and digital port HDCP mutexes, records content type and transcoders, and prefers HDCP 2.2 unless `force_hdcp14` is set. If HDCP 2.2 capability and prerequisites are present, `_intel_hdcp2_enable()` runs `hdcp2_authenticate_and_encrypt()`. That performs AKE, locality check, session key exchange, optional stream-type configuration, repeater topology validation, stream management, firmware port authentication, a required delay before encryption, hardware encryption enable, and DP MST stream encryption if applicable. If HDCP 2.2 fails and Type 1 content is not required, the code falls back to HDCP 1.4.

HDCP 1.4 enable uses `intel_hdcp1_enable()`: it checks key loadability, loads keys with retry and key clearing, adjusts HDMI line rekeying, then retries `intel_hdcp_auth()`. Authentication captures random An in hardware, writes An/Aksv through the shim, reads and validates BKSV, checks revocation, programs BKSV into hardware, enables signalling and encryption, validates Ri/R0, enables MST stream encryption when needed, and, for repeaters, calls `intel_hdcp_auth_downstream()` to read topology, validate downstream KSVs, and verify V prime through hardware SHA-1.

Disable flow uses `intel_hdcp_disable()`, which changes the local value to `UNDESIRED`, then calls `_intel_hdcp2_disable()` or `_intel_hdcp_disable()` depending on active encryption state. Both paths handle MST stream-encryption reference behavior through `dig_port->hdcp.num_streams`, tear down hardware encryption/signalling only when no protected streams remain, and close HDCP 2.2 firmware sessions.

Link checking is performed by delayed `intel_hdcp_check_work()`. It tries HDCP 2.2 first unless forced to 1.4, then HDCP 1.4. HDCP 2.2 link checks detect protected, topology-change, reauth, or failure responses and either refresh topology, mark userspace-visible protection `DESIRED`, or disable/recover. HDCP 1.4 link checks validate hardware encryption and shim Ri checks, then reauthenticate if needed.

Debugfs control and diagnostics are provided by `intel_hdcp_info()`, `intel_hdcp_connector_debugfs_add()`, `i915_hdcp_sink_capability`, and `i915_force_hdcp14`.

## Dependencies

This file depends on DRM HDCP helpers for constants, revoked KSV checking, content protection property updates, and HDCP 2.2 message structures. It uses i915 display register helpers (`intel_de_read/write/rmw`, wait helpers, display power wells, pcode key load) and platform macros from display runtime/platform descriptions. HDCP 2.2 firmware operations come through `struct i915_hdcp_arbiter` and its `i915_hdcp_ops`, supplied either by `intel_hdcp_gsc_message.c` or by the typed MEI component. Receiver I/O and bus behavior comes entirely through `intel_hdcp_shim.h`.

## Integration Points

- HDMI integration is through the HDMI shim instance in `intel_hdmi.c`.
- DP integration is not in this work item, but this file is written to accept DP and MST shims, including stream encryption and stream management hooks.
- Atomic modeset integration is through connector state fields `content_protection` and `hdcp_content_type`.
- Userspace integration is through DRM connector properties and uevents triggered by `drm_hdcp_update_content_protection()`.
- Firmware integration is through `display->hdcp.arbiter`, populated by component bind or GSC initialization.
- Platform integration is through display version checks, transcoders, port registers, power wells, and HDCP key fuse loading.

## Risks

The main risks are race and state-ordering issues around connector HDCP mutexes, digital-port HDCP mutexes, delayed work, and userspace property updates. MST is especially sensitive because several connectors can share a port-level HDCP session and `num_streams`, `auth_status`, and stream metadata must remain consistent. HDCP 2.2 firmware availability can change with MEI/GSC binding, so prerequisite checks must be kept strict. HDCP 1.4 repeater SHA-1 programming is byte-order and padding sensitive. Fallback from HDCP 2.2 to HDCP 1.4 must never happen for Type 1 content. Platform-specific line rekeying and key-load paths carry regression risk across display generations.

## Test and Build Signals

Build coverage should include i915 with and without `CONFIG_INTEL_MEI_HDCP`, and platforms that select GSC versus MEI. Runtime signals include successful content-protection property transitions to `ENABLED`, debugfs sink capability output, absence of repeated HDCP auth failures in DRM debug logs, and stable delayed link checks. Important scenarios are HDMI HDCP 1.4, HDMI HDCP 2.2, repeater topologies, revoked KSV handling, Type 1 content rejection on non-HDCP-2.2 paths, MST stream count changes, suspend/resume recovery, CP IRQ-triggered checks, and forced HDCP 1.4 via debugfs.
