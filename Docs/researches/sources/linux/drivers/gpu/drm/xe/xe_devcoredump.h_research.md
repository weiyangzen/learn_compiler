# Research: sources/linux/drivers/gpu/drm/xe/xe_devcoredump.h

## Purpose
`xe_devcoredump.h` declares Xe crash dump entry points and a reusable ASCII85 blob printer.

## Important APIs/Data Structures
- `xe_devcoredump()` captures a first-failure snapshot for a faulty exec queue/job when `CONFIG_DEV_COREDUMP` is enabled.
- `xe_devcoredump_init()` initializes device coredump state.
- Disabled builds provide no-op capture and success-return init stubs.
- `xe_print_blob_ascii85()` prints binary blobs as chunked ASCII85 text through a DRM printer.

## Control Flow
Probe initializes devcoredump support. Hang/reset paths call `xe_devcoredump()` with a reason format string. Snapshot data is later read through devcoredump infrastructure. Blob printers can be used by snapshot subcomponents.

## Dependencies
The header forward-declares DRM printer, Xe device, exec queue, and scheduler job. Enabled implementation depends on Linux devcoredump and Xe GuC/VM/scheduler snapshot providers.

## Integration Points
`xe_device.c` initializes this subsystem. GT reset/hang code can call the capture function. Snapshot modules use `xe_print_blob_ascii85()` for readable dump sections.

## Risks
No-op stubs mean callers must not assume dumps exist when the config option is off. The capture API accepts printf-style arguments and must only be called with valid queue/job lifetimes.

## Test/Build Signals
Build matrix should cover `CONFIG_DEV_COREDUMP` enabled and disabled. Runtime hang-injection tests can verify a devcoredump node appears and contains formatted sections.
