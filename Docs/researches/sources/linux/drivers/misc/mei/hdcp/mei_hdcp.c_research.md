# Research: sources/linux/drivers/misc/mei/hdcp/mei_hdcp.c

## Purpose
`mei_hdcp.c` is a MEI client-bus driver that translates i915 HDCP 2.2 authentication operations into ME firmware command payloads. It registers an `i915_hdcp_ops` implementation and uses the component framework to bind the MEI HDCP firmware client to the matching Intel graphics device.

## Important APIs/Data Structures
The main operation table is `mei_hdcp_ops`, implementing session initiation, receiver certificate verification, H-prime/L-prime/M-prime validation, pairing info storage, locality check, session key retrieval, repeater topology validation, authentication enable, and session close. Each operation builds a `wired_cmd_*_in` structure, sends it with `mei_cldev_send()`, receives a `wired_cmd_*_out` response with `mei_cldev_recv()`, checks `header.status`, and fills DRM HDCP structures. The driver also defines component master callbacks, a typed component match function, the HDCP MEI UUID, a MEI client ID table, and `mei_hdcp_probe()`/`mei_hdcp_remove()`.

## Control Flow
Probe enables the MEI client device, allocates an `i915_hdcp_arbiter`, adds a typed component match for an Intel VGA i915 HDCP subcomponent sharing the same parent PCH relationship, and registers a component master. Bind publishes `mei_hdcp_ops` and the MEI device to i915, then calls `component_bind_all()`. During authentication, i915 invokes the ops in HDCP protocol order; each op performs synchronous send/receive to ME firmware. Remove unregisters the component master, frees state, clears drvdata, and disables the MEI client.

## Dependencies
The file depends on MEI client-bus APIs (`mei_cldev_enable()`, `mei_cldev_send()`, `mei_cldev_recv()`, `mei_cldev_disable()`), Linux component framework, PCI helpers, DRM connector types, `i915_component` and `i915_hdcp_interface` definitions, and command structures from `mei_hdcp.h`.

## Integration Points
The MEI bus matches the HDCP firmware UUID. The component framework integrates with i915 through `I915_COMPONENT_HDCP`. The i915 HDCP implementation consumes the exported `i915_hdcp_ops` callbacks and passes `struct hdcp_port_data` plus HDCP protocol message structures.

## Risks
All ME firmware operations are synchronous, so hangs or long firmware latency can propagate to the caller. Most functions validate null pointers and firmware status, but they trust structure sizes and protocol constants from `mei_hdcp.h`. `mei_hdcp_verify_mprime()` allocates a variable-sized command using `data->k`; incorrect stream counts or array contents can fail allocation or produce invalid firmware payloads. Component matching is topology-specific and can fail if device parent relationships change.

## Test/Build Signals
Build requires MEI client-bus, DRM/i915 HDCP headers, and component symbols. Runtime signals include successful probe, component bind with i915, HDCP authentication completing through all ops, and firmware status values equal to `FW_HDCP_STATUS_SUCCESS`. Failure logs include `mei_cldev_send`, `mei_cldev_recv`, component master add, enable, and command-status errors.
