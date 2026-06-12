# Research: sources/linux/drivers/gpu/drm/xe/xe_psmi.h

## Purpose
`xe_psmi.h` declares initialization and debugfs registration entry points for PSMI capture-buffer support.

## Important APIs/Data Structures
- `xe_psmi_init(struct xe_device *xe)` sets up cleanup for PSMI if enabled.
- `xe_psmi_debugfs_register(struct xe_device *xe)` exposes PSMI debugfs controls if enabled.
- `struct xe_device` is forward-declared.

## Control Flow
The header has no runtime control flow. The implementation performs configfs gating in both exported functions.

## Dependencies
No headers are included; the API is intentionally narrow.

## Integration Points
- Device probe/init code calls `xe_psmi_init()`.
- Debugfs setup code calls `xe_psmi_debugfs_register()`.
- `xe_psmi.c` implements the functions and stores state under `xe->psmi`.

## Risks
- Call order matters: debugfs registration expects the DRM primary minor/debugfs root to exist.
- Both functions silently return success/no files when PSMI is disabled, so callers should not use return value as proof of availability.

## Test/Build Signals
- Compile/link coverage verifies the implementation.
- Runtime signal is PSMI debugfs file creation only when configfs enables it.
