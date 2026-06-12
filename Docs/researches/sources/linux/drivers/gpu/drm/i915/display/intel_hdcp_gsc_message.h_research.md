# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.h

## Purpose

`intel_hdcp_gsc_message.h` declares the small public interface for the GSC-backed HDCP 2.2 firmware adapter. It allows the common HDCP component lifecycle in `intel_hdcp.c` to initialize and finalize the GSC transport without exposing command details.

## Important APIs and Data Structures

- `intel_hdcp_gsc_init(struct intel_display *display)` allocates and installs the GSC HDCP arbiter and context.
- `intel_hdcp_gsc_fini(struct intel_display *display)` releases the context and arbiter.
- `struct intel_display` is forward-declared so callers do not need implementation details from the GSC message file.

## Control Flow

The common HDCP code calls `intel_hdcp_gsc_init()` during component initialization on platforms that select GSC. On driver teardown or HDCP component finalization, it calls `intel_hdcp_gsc_fini()`. All actual HDCP command sequencing remains private to the C file through the `i915_hdcp_ops` table installed by init.

## Dependencies

The header has no includes beyond its guard and a forward declaration. The implementation depends on the HDCP firmware interface and parent GSC helpers, but consumers of this header only see the display pointer contract.

## Integration Points

This header integrates `intel_hdcp.c` with `intel_hdcp_gsc_message.c`. It is intentionally narrow: the common HDCP code does not call individual GSC command helpers directly, but instead talks through `display->hdcp.arbiter->ops` after initialization.

## Risks

The small API hides lifecycle requirements. Callers must ensure `intel_hdcp_gsc_init()` is called only for supported platforms and `intel_hdcp_gsc_fini()` is not raced against in-flight HDCP 2.2 operations. Any signature change here must be reflected in the component lifecycle code.

## Test and Build Signals

Compile-time signals are unresolved declarations or mismatched prototypes in `intel_hdcp.c` and `intel_hdcp_gsc_message.c`. Runtime signals are successful GSC component initialization on display version 14 and newer, and clean cleanup without stale `display->hdcp.gsc_context` or arbiter pointers.
