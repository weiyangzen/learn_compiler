# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_debug.h

## Purpose
`dp_debug.h` declares DP debugfs initialization and provides a stub when debugfs is disabled.

## Important APIs/Data Structures
The primary API is `msm_dp_debug_init()`, which accepts device, panel, link, connector, debugfs root, and eDP/DP selector arguments. Under `CONFIG_DEBUG_FS`, it is implemented in `dp_debug.c`; otherwise a static inline stub returns `-EINVAL`.

## Control Flow
DP display setup can call `msm_dp_debug_init()` unconditionally. When debugfs is enabled, files are created; when disabled, the stub reports that debug setup is unavailable.

## Dependencies
The header includes DP panel and link headers and relies on Linux/DRM declarations for `struct device`, `struct drm_connector`, and `struct dentry` from the broader include context.

## Integration Points
This header is consumed by DP display setup code that creates connector debugfs entries. It gates debug-only behavior behind `CONFIG_DEBUG_FS` without requiring callers to wrap every call site.

## Risks
Returning `-EINVAL` from the stub means callers should not treat debug initialization failure as fatal when debugfs is disabled. The function documentation says "DisplayPlot" and mentions a pointer return, but the actual API returns an int, indicating stale comments.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_DEBUG_FS`. Runtime validation with debugfs enabled should show DP debug files under the connector root; with debugfs disabled, display operation should continue despite the stub return.
