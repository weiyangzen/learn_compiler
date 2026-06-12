# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_device.h

## Purpose
This header defines display platform flags, display capability macros, runtime/device information structures, register-offset helpers, and device probe/query declarations for the Intel display subsystem.

## Important APIs/Data Structures
- `INTEL_DISPLAY_PLATFORMS(func)`: canonical platform/subplatform flag list.
- `struct intel_display_platforms`: bitfield/bitmap union for platform flags.
- Feature macros: `HAS_*`, `DISPLAY_VER()`, `DISPLAY_VERx100()`, `IS_DISPLAY_VER()`, `IS_DISPLAY_STEP()`, `DISPLAY_INFO()`, and `DISPLAY_RUNTIME_INFO()`.
- Register offset helpers: `INTEL_DISPLAY_DEVICE_PIPE_OFFSET()`, `INTEL_DISPLAY_DEVICE_TRANS_OFFSET()`, `INTEL_DISPLAY_DEVICE_CURSOR_OFFSET()`, and `DISPLAY_MMIO_BASE()`.
- `struct intel_display_runtime_info`: runtime IP version, step, clocks, pipe/transcoder/port masks, plane/scaler counts, and dynamic feature flags.
- `struct intel_display_device_info`: static defaults, DBUF info, capability flags, register offsets, and color LUT metadata.
- Public declarations for device probe/remove, runtime init, print, presence, and enablement checks.

## Control Flow
The header encodes feature decisions through macros that combine static device info, runtime info, and platform flags. Probe code fills the backing structures; all later display code uses these macros to select hardware paths, register addresses, feature availability, and iteration masks.

## Dependencies
- Linux bit operations and types.
- `intel_display_limits.h` for pipe, transcoder, port, and array sizes.
- Forward declarations for `drm_printer`, `intel_display`, `intel_display_parent_interface`, and `pci_dev`.

## Integration Points
- Used by `intel_display_device.c` to populate platform descriptors and by nearly every display implementation file to query generation/features.
- Provides the `HAS_DISPLAY()` predicate used by staged driver probe, IRQ setup, debugfs registration, and removal paths.
- Register-offset macros integrate static descriptor offsets with the display MMIO base.

## Risks
- Platform macros centralize many hardware decisions; an incorrect predicate can enable unsupported hardware programming.
- `IS_DISPLAY_STEP()` warns if step information is unset, so callers must only use it after runtime stepping is initialized.
- Static and runtime feature split must be maintained carefully; runtime fuses can disable capabilities even when static info advertises them.

## Test/Build Signals
- Broad compile coverage validates macro syntax and structure fields.
- Runtime signals include correct feature dumps from `intel_display_device_info_print()` and debugfs display caps.
- Platform-specific CI should exercise representative devices across display versions and subplatforms.
