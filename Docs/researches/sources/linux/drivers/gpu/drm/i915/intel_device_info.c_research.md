# Research: sources/linux/drivers/gpu/drm/i915/intel_device_info.c

## Purpose
This file initializes, refines, and prints i915 device and runtime platform information. It maps platform enum values to names, marks subplatform bits from PCI device IDs, reads early GMD IP versions, applies runtime policy tweaks, and copies static match data into per-device runtime state.

## Important APIs/Data Structures
- `platform_names[]` and `intel_platform_name()` provide platform enum-to-string mapping.
- `intel_device_info_print()` and `intel_driver_caps_print()` emit debug information.
- Subplatform device-id arrays cover ULT, ULX, PORTF, UY, N, RPL/RPLU, DG2 G10/G11/G12/D, and ARL H/U/S.
- `intel_device_info_subplatform_init()` initializes platform and subplatform mask bits.
- `ip_ver_read()` and `intel_ipver_early_init()` read GMD graphics/media IP versions.
- Public initialization functions: `intel_device_info_driver_create()`, `intel_device_info_runtime_init_early()`, `intel_device_info_runtime_init()`.

## Control Flow
At driver create, static `intel_device_info` match data is stored and its initial runtime info is copied. Early runtime init reads GMD IDs before normal MMIO setup and marks platform/subplatform masks from PCI IDs. Later runtime init applies register- or environment-dependent decisions, such as disabling ppGTT on gen6 with active VT-d. Debug printers expose the final values.

## Dependencies
- PCI ID macro tables from DRM Intel PCI headers.
- i915 platform predicates, runtime info macros, GMD ID register definitions, and MMIO offset helpers.
- PCI direct mapping via `pci_iomap_range()` for early GMD reads before regular MMIO setup.
- DRM printer and string helper APIs.

## Integration Points
- `intel_device_info.h` defines the structures and enum values populated here.
- Platform masks back the `IS_PLATFORM()` and subplatform checks used throughout i915.
- Runtime graphics/media IP versions inform feature and workaround selection before full hardware setup.
- Driver logs and debugfs-style printers use the print helpers for diagnostics.

## Risks
- PCI ID tables must stay aligned with platform definitions; a missing ID can disable subplatform-specific workarounds.
- Early GMD reads bypass normal uncore MMIO, so mapping failures or unexpected register values must be handled conservatively.
- Platform mask array sizing is guarded but still a maintenance point when adding platforms.
- Runtime policy changes such as ppGTT disabling affect memory-management behavior globally.

## Test/Build Signals
- `BUILD_BUG_ON` ensures platform name array size and engine-mask assumptions are valid.
- `drm_WARN_ON` and debug messages catch invalid platform names and unexpected GMD versions.
- Compile-time PCI ID macro expansion validates many subplatform arrays.
