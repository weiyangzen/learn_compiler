# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdcp.h

## Purpose

`intel_hdcp.h` is the public display-side interface for the shared i915 HDCP implementation. It declares the entry points used by connector initialization, atomic modeset code, runtime enable/disable paths, component setup/teardown, IRQ handling, diagnostics, and debugfs registration.

## Important APIs and Data Structures

- `HDCP_ENCRYPT_STATUS_CHANGE_TIMEOUT_MS` defines the shared 50 ms timeout used when waiting for hardware encryption status transitions.
- `intel_hdcp_init()` initializes a connector with a digital port and a bus-specific `intel_hdcp_shim`.
- `intel_hdcp_enable()`, `intel_hdcp_disable()`, and `intel_hdcp_update_pipe()` expose the runtime HDCP state machine.
- `intel_hdcp_atomic_check()` lets atomic connector checks force modesets or preserve desired protection state.
- `intel_hdcp_cancel_works()` and `intel_hdcp_cleanup()` manage delayed work and connector teardown.
- `is_hdcp_supported()` exposes platform/port capability filtering to connector setup code.
- `intel_hdcp_component_init()` and `intel_hdcp_component_fini()` manage global HDCP firmware component availability.
- `intel_hdcp_handle_cp_irq()` lets DP/connector IRQ paths trigger link checks.
- `intel_hdcp_info()` and `intel_hdcp_connector_debugfs_add()` provide diagnostics.

The header deliberately uses forward declarations for DRM and i915 display types, keeping consumers from depending on HDCP internals.

## Control Flow

Consumers generally call `is_hdcp_supported()` during connector creation. If true, they call `intel_hdcp_init()` with the connector, digital port, and protocol shim. During atomic commits, the display code calls `intel_hdcp_atomic_check()` while building state, then `intel_hdcp_enable()` or `intel_hdcp_update_pipe()` around modeset/fastset behavior. Disconnect or property changes call `intel_hdcp_disable()`. Driver unload and connector destruction call `intel_hdcp_cancel_works()`, `intel_hdcp_cleanup()`, and the global component finalizer as appropriate.

## Dependencies

The header only includes `<linux/types.h>` and otherwise relies on forward declarations. Its implementation dependencies live in `intel_hdcp.c`, while shim shape is declared in `intel_hdcp_shim.h`.

## Integration Points

The key integration point is the `const struct intel_hdcp_shim *` argument to `intel_hdcp_init()`, which binds protocol-specific HDMI or DP receiver I/O into the common HDCP engine. The component functions integrate with platform-level firmware services, while debugfs and seq-file functions integrate with connector diagnostics.

## Risks

Because this header exposes the HDCP lifecycle, call ordering matters. Calling enable/update before successful initialization leaves `hdcp->shim` unset and results in no-op or error behavior. Cleanup must happen after userspace can no longer re-enable the connector, otherwise delayed work can be recreated. Header changes can have broad build impact because this file is included by connector and encoder setup code.

## Test and Build Signals

Compile-time signals are missing prototypes, incomplete forward declarations, or mismatched function signatures in HDMI/DP call sites. Runtime signals include connector content-protection property availability, successful enable/disable transitions, cancelled work during teardown, and debugfs files appearing only for supported connector types.
