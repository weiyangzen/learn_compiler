# Research: sources/linux/drivers/acpi/video_detect.c

## Purpose
This file centralizes ACPI backlight policy selection. It decides whether Linux should expose vendor, ACPI video, native GPU, `nvidia-wmi-ec`, Apple gmux, Dell UART, or no backlight interface at all. The decision is based on kernel command line overrides, a large DMI quirk table, ACPI video capability discovery, and a few special platform probes.

## Important APIs/Data Structures
- `enum acpi_backlight_type __acpi_video_get_backlight_type(bool native, bool *auto_detect)` is the exported decision API used by backlight and GPU drivers.
- `acpi_video_parse_cmdline()` maps `acpi_video_backlight_string` values like `vendor`, `video`, `native`, `nvidia_wmi_ec`, `apple_gmux`, `dell_uart`, and `none` into `acpi_backlight_cmdline`.
- `find_video()` walks ACPI device nodes, matches `ACPI_VIDEO_HID`, and accumulates `acpi_is_video_device()` capability bits into `video_caps`.
- `video_detect_dmi_table[]` is the core policy table. Each entry runs a callback that forces `acpi_backlight_dmi` to vendor, video, or native.
- Special probes include `nvidia_wmi_ec_supported()`, `apple_gmux_detect()`, and `acpi_dev_present("DELL0501", NULL, -1)`.

## Control Flow
Initialization is lazy and guarded by `init_mutex`. The first call to `__acpi_video_get_backlight_type()` parses command-line state, runs DMI matching, walks the ACPI namespace to collect video capability bits, and caches special-platform booleans. Later calls reuse that cached state and only update `native_available` when the caller passes `native=true`.

Decision order is strict:
1. Command-line override wins.
2. DMI quirk override wins.
3. Autodetection enables the `auto_detect` out-parameter.
4. Special backlight providers are preferred in order: NVIDIA WMI EC, Apple gmux, Dell UART.
5. ACPI video is chosen if firmware advertises backlight support and native should not be preferred.
6. Native is chosen if available.
7. If firmware targets Windows 8+ and neither ACPI video nor native is usable, return `acpi_backlight_none`.
8. Otherwise fall back to `acpi_backlight_vendor`.

## Dependencies
- ACPI core APIs: namespace walking, device matching, video capability checks, OSI checks.
- DMI matching for model-specific quirks.
- PCI lookup in `find_video()` and the Toshiba Portégé callback.
- Optional x86/WMI support for `nvidia-wmi-ec`.
- Apple gmux support and Dell UART ACPI presence checks.

## Integration Points
- GPU/native backlight drivers call this logic indirectly through ACPI video helpers.
- Platform backlight drivers rely on the result to decide whether to register or suppress competing backlight devices.
- The large DMI table is a maintenance interface: new hardware quirks are usually added here instead of in per-driver code.

## Risks
- The DMI table is policy-heavy and easy to regress: a mistaken match can force the wrong backlight provider on unrelated hardware.
- `native_available` is sticky after any caller reports native support, so call ordering matters.
- The fallback from missing native support to vendor or none is heuristic and intentionally handles pre-Windows-8 and post-2023 firmware differently.
- Special-provider precedence can mask ACPI video even when firmware exposes both paths.

## Test/Build Signals
- File is only built when ACPI video support is enabled; the header comment notes that without ACPI video support the exported choice defaults to vendor elsewhere.
- `CONFIG_X86` gates real `nvidia_wmi_ec_supported()` logic; non-x86 builds get a stub returning `false`.
- Build validation is mostly compile-time through included subsystem headers; behavior validation depends on booting representative DMI-quirked platforms and checking the chosen backlight type and registered `/sys/class/backlight` devices.
