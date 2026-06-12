# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_log.h

## Purpose
Defines GuC log buffer sizing, log-level conversion macros, and the public GuC log API.

## Important APIs/Data Structures
- `XE_GUC_LOG_*_BUFFER_SIZE`, `GUC_LOG_SIZE`, and offset macros lay out event, crash dump, and state-capture buffers.
- `GUC_LOG_LEVEL_*`, `GUC_LOG_LEVEL_IS_ENABLED()`, `GUC_LOG_LEVEL_IS_VERBOSE()`, `GUC_LOG_LEVEL_TO_VERBOSITY()`, and `GUC_VERBOSITY_TO_LOG_LEVEL()` normalize driver log levels to GuC controls.
- Public functions include init, print, LFD print, dmesg print, snapshot capture/print/free, level getter, and overflow check.

## Control Flow
No executable flow beyond the inline getter and expression macros. Buffer sizes vary with `CONFIG_DRM_XE_DEBUG_GUC` and `CONFIG_DRM_XE_DEBUG`.

## Dependencies
Includes `xe_guc_log_types.h` and GuC log ABI constants. It forward declares DRM printer and device types.

## Integration Points
Used by GuC load/configuration, debugfs, devcoredump, CT error handling, and any code needing GuC log snapshots. The size and offset macros define the shared buffer layout expected by GuC firmware.

## Risks
Changing sizes or offsets affects firmware-visible memory layout. Log-level macros encode GuC-specific semantics where disabled, nonverbose, and verbosity values are not a direct linear mapping.

## Test/Build Signals
Build configuration changes alter buffer sizes. Runtime validation includes GuC accepting log parameters, correct debugfs output, and no overflow or layout mismatch in firmware log parsing.
