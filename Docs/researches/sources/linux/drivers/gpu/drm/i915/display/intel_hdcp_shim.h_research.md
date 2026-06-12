# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdcp_shim.h

## Purpose

`intel_hdcp_shim.h` defines the protocol-adaptation interface between the common HDCP state machine and bus-specific receiver communication. It documents and declares how HDMI and DP differ for HDCP receiver register access, signalling, stream encryption, capability detection, and HDCP 2.2 message transport.

## Important APIs and Data Structures

- `enum check_link_response` normalizes HDCP 2.2 link-check outcomes: protected, topology change, integrity failure, and reauth request.
- `struct intel_hdcp_shim` contains HDCP 1.4 callbacks for An/Aksv output, BKSV/BSTATUS/Ri/V prime reads, repeater detection, KSV FIFO readiness/read, signalling toggles, optional stream encryption, link checks, and HDCP 1.4 capability.
- The same shim contains HDCP 2.2 callbacks for sink capability, message write/read, stream type configuration, stream encryption, link integrity checks, and remote HDCP capability.
- `protocol` records the firmware-facing `enum hdcp_wired_protocol`, such as HDMI or DP.

## Control Flow

The common HDCP code stores a shim pointer during `intel_hdcp_init()`. During HDCP 1.4 authentication it calls the shim to write An/Aksv, read receiver values over the protocol bus, enable/disable signalling, check the link, and optionally enable per-stream encryption. During HDCP 2.2 authentication it uses the shim to exchange HDCP 2.2 messages with the sink and to handle protocol-specific stream type and link-check behavior. Optional callbacks are checked before use where not every protocol needs them.

## Dependencies

The header includes `<drm/intel/i915_hdcp_interface.h>` for `enum hdcp_wired_protocol` and related HDCP firmware interface definitions. It forward-declares i915 connector, digital port, and transcoder types.

## Integration Points

Each physical protocol supplies a static `struct intel_hdcp_shim` implementation. In this work item, `intel_hdmi.c` provides `intel_hdmi_hdcp_shim` backed by DDC/I2C and DDI signalling. The common HDCP core in `intel_hdcp.c` consumes the shim exclusively and therefore avoids hardcoding DP AUX versus HDMI DDC differences.

## Risks

The shim is a cross-module contract, so callback semantics must stay precise. Returning inconsistent error codes, failing to fill output buffers, or omitting required callbacks can break common authentication. Optional callbacks need careful null checks. HDCP 2.2 link response values must match common recovery logic, because topology changes and reauthentication requests lead to different actions.

## Test and Build Signals

Compile-time signals include missing callback prototypes or incompatible callback signatures in shim implementations. Runtime signals include successful HDCP 1.4 and 2.2 authentication for each protocol shim, correct repeater handling, accurate capability reporting, and link-check recovery behavior matching the returned `enum check_link_response`.
