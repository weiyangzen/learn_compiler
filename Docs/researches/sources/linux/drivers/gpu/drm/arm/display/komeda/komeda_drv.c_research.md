# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_drv.c

## Purpose
This file is the platform driver entry point for the Komeda DRM driver. It wires device-tree compatible strings to D71 identification, creates the hardware device, attaches DRM/KMS, and manages runtime/system PM.

## Important APIs/data structures
`struct komeda_drv` stores the paired `komeda_dev` and `komeda_kms_dev`. Important functions are `dev_to_mdev()`, `komeda_platform_probe()`, `komeda_platform_remove()`, `komeda_platform_shutdown()`, runtime PM callbacks, and system suspend/resume callbacks. The OF table matches `arm,mali-d71`, `arm,mali-d32`, and `armchina,linlon-d6`.

## Control flow
Probe sets a 40-bit DMA mask, allocates driver state, creates the hardware device, enables runtime PM, resumes if runtime PM is unavailable, attaches KMS, stores drvdata, and starts DRM client setup. Remove detaches KMS, disables or manually suspends PM, destroys the hardware device, and clears drvdata. Shutdown calls atomic KMS shutdown. PM suspend/resume coordinate DRM mode config helper suspend/resume with low-level device suspend/resume.

## Dependencies
It depends on Linux module/platform/OF/PM runtime APIs and DRM client/module/OF helpers. It calls `komeda_dev_*` and `komeda_kms_*` APIs.

## Integration points
This file registers the driver through `drm_module_platform_driver()`, making the Komeda stack visible to the platform bus and DRM subsystem.

## Risks
Ordering matters: KMS must detach before hardware destruction, and PM state must match whether runtime PM was enabled. Probe error paths must free `mdrv` and destroy `mdev` without double-freeing devm resources.

## Test/build signals
Signals include module load/unload success, probe against supported compatible strings, DRM device registration, and clean suspend/resume/remove without leaks or use-after-free warnings.
