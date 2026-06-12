# Research: sources/linux/drivers/gpu/drm/xe/xe_printk.h

## Purpose
`xe_printk.h` provides Xe-specific logging macros and `drm_printer` constructors that route formatted output through a device's DRM logging context.

## Important APIs/Data Structures
- `xe_err()`, `xe_warn()`, `xe_notice()`, `xe_info()`, and `xe_dbg()` wrap DRM logging levels.
- `xe_err_once()` and `xe_err_ratelimited()` provide common variants.
- `xe_WARN()`, `xe_WARN_ON()`, `xe_WARN_ONCE()`, and `xe_WARN_ON_ONCE()` wrap DRM warning helpers.
- `xe_err_printer()`, `xe_info_printer()`, and `xe_dbg_printer()` construct `struct drm_printer` values.
- Internal printer functions format `va_format` payloads through Xe logging.

## Control Flow
Logging macros expand directly to DRM logging calls. Printer callbacks receive a `drm_printer`, recover `xe_device` from `p->arg`, and emit at the selected level. The debug printer redirects through `drm_dbg_printer()` while preserving origin information.

## Dependencies
The header depends on `drm/drm_print.h` and `xe_device_types.h` for the embedded DRM device.

## Integration Points
- Xe subsystems include this header for device-scoped logging.
- Dump helpers can return a `drm_printer` that writes to Xe err/info/debug output.
- `xe_pci_rebar.c` and other files use these macros for user-visible probe diagnostics.

## Risks
- `__XE_PRINTK_FMT()` currently passes format strings through unchanged; if device prefixes are later added, all macros are affected.
- Printer helpers assume `p->arg` is a valid `struct xe_device`.
- Debug printer origin handling matters for useful dynamic-debug callsite reporting.

## Test/Build Signals
- Compile coverage validates macro expansion across callsites.
- Runtime signal is correctly prefixed DRM logs and functional debug-printer output in dump paths.
