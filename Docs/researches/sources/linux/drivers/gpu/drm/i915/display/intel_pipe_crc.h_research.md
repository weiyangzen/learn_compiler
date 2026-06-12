# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pipe_crc.h

## Purpose
This header declares Intel CRTC pipe CRC initialization, source enumeration, source verification, and enable/disable hooks, with stubs when debugfs CRC support is disabled.

## Important APIs/Data Structures
Under `CONFIG_DEBUG_FS`, it declares `intel_crtc_crc_init()`, `intel_crtc_set_crc_source()`, `intel_crtc_verify_crc_source()`, `intel_crtc_get_crc_sources()`, `intel_crtc_disable_pipe_crc()`, and `intel_crtc_enable_pipe_crc()`. Without debugfs, init/enable/disable are inline no-ops and the CRTC CRC callback names are defined as `NULL`.

## Control Flow
The only flow is compile-time selection based on `CONFIG_DEBUG_FS`.

## Dependencies
It includes Linux types and forward declares `struct drm_crtc` and `struct intel_crtc`.

## Integration Points
CRTC initialization and DRM CRC callback registration can include this header unconditionally while debugfs-disabled builds compile out active CRC support.

## Risks
The `NULL` callback defines are intentional but require users to assign them only where the DRM core accepts absent callbacks. Debugfs-disabled builds cannot validate CRC source behavior.

## Test/Build Signals
Build both debugfs-enabled and disabled configurations. Runtime behavior exists only in debugfs-enabled builds via `intel_pipe_crc.c`.
