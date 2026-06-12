# Research: sources/linux/include/video/of_display_timing.h

## Purpose
`of_display_timing.h` declares device-tree helpers for reading display timing descriptions from OF nodes, with no-OF stubs for non-device-tree builds.

## Important APIs/Data Structures
`OF_USE_NATIVE_MODE` is defined as `-1` for selecting the native mode. Forward declarations cover `struct device_node`, `struct display_timing`, and `struct display_timings`. With `CONFIG_OF`, the APIs are `of_get_display_timing()` and `of_get_display_timings()`. Without `CONFIG_OF`, inline stubs return `-ENOSYS` and `NULL`.

## Control Flow
Display drivers call `of_get_display_timing()` for a named timing or `of_get_display_timings()` for the full timing set. The call either parses OF data when enabled or fails predictably through the inline stubs when OF support is absent.

## Dependencies
The header includes `<linux/errno.h>` for `-ENOSYS`. It relies on OF and display timing structures being defined by the implementation or by including code when actual parsing is used.

## Integration Points
It integrates panel/display drivers with device-tree timing data. It also bridges to generic display-timing structures used by videomode conversion and mode setup code.

## Risks
Drivers must handle `-ENOSYS` or `NULL` from non-OF builds. The native-mode sentinel is a negative index, so callers must not treat all indices as unsigned. The header only declares parsing, so ownership/lifetime of returned `struct display_timings` must follow the implementation contract.

## Test/Build Signals
Build signals include both `CONFIG_OF=y` and `CONFIG_OF=n` configurations compiling users of the helper. Runtime signals are successful timing lookup from a device tree and graceful fallback when timing nodes are absent or OF is disabled.
