# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_device.c

## Purpose
This file identifies Intel display platforms, maps PCI IDs and GMD display IP versions to display capability tables, allocates and initializes `struct intel_display`, derives runtime display masks/capabilities from fuses and registers, and prints display device information.

## Important APIs/Data Structures
- Descriptor structs: `struct stepping_desc`, `struct subplatform_desc`, and `struct platform_desc`.
- Large static platform tables: per-platform `intel_display_device_info` instances and `platform_desc` entries from i830 through novalake-class devices.
- PCI/GMD lookup tables: `intel_display_ids[]` and `gmdid_display_map[]`.
- Probe/lifetime APIs: `intel_display_device_probe()`, `intel_display_device_remove()`.
- Runtime init and query APIs: `intel_display_device_info_runtime_init()`, `intel_display_device_info_print()`, `intel_display_device_present()`, and `intel_display_device_enabled()`.

## Control Flow
Probe allocates `struct intel_display`, attaches the DRM backpointer and parent interface, copies display parameters, rejects known no-display devices, locates a platform descriptor by PCI ID, optionally reads `GMD_ID_DISPLAY` for newer platforms, copies default runtime info, merges subplatform flags, computes stepping, and logs the detected display. Runtime initialization adjusts port masks, scaler counts, sprite counts, pipe/transcoder/FBC masks, HDCP/DMC/DSC flags, DBUF overlap support, eDP-on-Type-C support, and raw clock based on platform version, workarounds, fuse registers, and capability registers. If display is fused off, runtime info is zeroed and DRM modeset/atomic features are disabled.

## Dependencies
- Linux PCI support and DRM color/driver/print helpers.
- Intel PCI ID macros from `<drm/intel/pciids.h>`.
- Display register, power, type, workaround, FBC, parameter, DE, CX0 PHY, and stepping headers.

## Integration Points
- Creates the `intel_display` object consumed by `intel_display_core.h` users and staged driver probe in `intel_display_driver.c`.
- Provides `DISPLAY_INFO()` and `DISPLAY_RUNTIME_INFO()` backing data used by macros in `intel_display_device.h`.
- Runtime masks drive pipe/port/transcoder iteration throughout display code.
- Fused-off handling modifies `display->drm->driver_features`, affecting DRM core behavior.

## Risks
- Platform tables are dense and order-sensitive; wrong flags, offsets, masks, or stepping maps can misprogram hardware across an entire generation.
- GMD ID probing depends on temporary PCI BAR mapping before normal display initialization.
- Runtime fuse handling must be correct before later probe phases allocate pipes, planes, and encoders.
- The subset source shows suspicious duplicate or malformed initializer lines in places; this file should be treated as high priority for compile validation.

## Test/Build Signals
- Compile coverage catches initializer, macro, and descriptor-table syntax errors.
- Boot/probe logs should show the expected platform/subplatform, display version, integrated/discrete status, and stepping.
- Runtime validation should cover fused-off devices, no-display IDs, GMD-ID platforms, subplatform matching, pipe/port mask derivation, and display-parameter `disable_display` handling.
