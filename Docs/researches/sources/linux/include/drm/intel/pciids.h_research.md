# Research: sources/linux/include/drm/intel/pciids.h

## Purpose
Provides macro-expanded Intel graphics PCI ID lists spanning old i8xx/i9xx generations through newer platforms such as LNL, BMG, PTL, WCL, NVL, and CRI.

## Important APIs/Data Structures
Kernel-only helper macros `INTEL_PCI_DEVICE`, `INTEL_VGA_DEVICE`, and `INTEL_QUANTA_VGA_DEVICE` create PCI ID table entries. Platform list macros such as `INTEL_I810_IDS`, `INTEL_GEN*`, `INTEL_LNL_IDS`, `INTEL_BMG_IDS`, `INTEL_PTL_IDS`, `INTEL_NVLS_IDS`, and `INTEL_NVLP_IDS` expand caller-supplied macros over device IDs.

## Control Flow
Drivers pass their own macro and optional driver-data argument to a platform ID list; the preprocessor expands it into PCI table entries or other per-ID data structures.

## Dependencies
Depends on PCI constants when `__KERNEL__` helper macros are used. The ID list macros themselves are preprocessor-only data.

## Integration Points
Integrates Intel PCI device matching across DRM drivers and shared tables. It lets multiple consumers reuse the same hardware ID inventory while attaching different platform info.

## Risks
PCI IDs are hardware ABI. Missing IDs prevent probe, wrong grouping attaches incorrect platform data, and preprocessor punctuation in list macros must be maintained exactly.

## Test/Build Signals
Build signals are successful PCI table expansion. Runtime signals are probe matching on supported Intel graphics devices and correct `driver_data` selection for the matched generation.
