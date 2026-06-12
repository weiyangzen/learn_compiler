# Research: sources/linux/drivers/video/fbdev/riva/nv_type.h

## Purpose
`nv_type.h` is a compact chipset-ID definition header for the RIVA framebuffer driver. It maps NVIDIA and SGS-Thomson vendor/device IDs into combined 32-bit `NV_CHIP_*` constants used throughout setup, memory sizing, arbitration, and laptop/dual-head detection.

## Important APIs/Data Structures
There are no functions or structs in this file. The important API is the set of preprocessor constants such as `NV_CHIP_RIVA_128`, `NV_CHIP_TNT`, `NV_CHIP_GEFORCE2_GO`, `NV_CHIP_IGEFORCE2`, and fallback numeric IDs such as `NV_CHIP_0x01F0`. Each value is formed as `(PCI_VENDOR_ID_* << 16) | PCI_DEVICE_ID_*` or a literal device number, matching `struct riva_par::Chipset`.

## Control Flow
The header has no runtime control flow. Its constants become switch and comparison keys in `nv_driver.c` and `riva_hw.c`. During probe, `fbdev.c` sets `par->Chipset = (pd->vendor << 16) | pd->device`; later helpers compare that field against these macros to special-case integrated GPUs, mobile chips, CRTC routing, two-head support, and arbitration.

## Dependencies
This header depends on Linux PCI vendor/device ID macros being visible to the including translation unit. It is included by `nv_driver.c` and `riva_hw.c`; those files include `<linux/pci_ids.h>` or equivalent PCI headers before use.

## Integration Points
The file integrates the PCI ID namespace with local RIVA logic. `riva_get_memlen()` uses `NV_CHIP_IGEFORCE2` and `NV_CHIP_0x01F0` for integrated memory sizing. `riva_common_setup()` and `nv10GetConfig()` use these constants for mobile and dual-head behavior. `CalcStateExt()` uses integrated-chip constants to choose `nForceUpdateArbitrationSettings()` instead of standard NV10 arbitration.

## Risks
The constants are only as complete as the supported PCI ID set in `fbdev.c`; missing or mismatched IDs can leave hardware on generic paths. Some names refer to older PCI ID macro spellings and some literals are unnamed device IDs, so kernel PCI ID churn can break compilation or silently reduce clarity. Because the macros are combined vendor/device values, comparing them to raw `pdev->device` would be incorrect.

## Test/Build Signals
Build signal is successful compilation of `nv_driver.c` and `riva_hw.c` with all referenced PCI ID macros defined. Runtime signal is correct branching for mobile, integrated, and two-head devices when `par->Chipset` matches these constants.
