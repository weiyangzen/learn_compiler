# Research: sources/linux/drivers/ufs/Kconfig

## Purpose
This top-level Kconfig file defines the `SCSI_UFSHCD` menu option for Universal Flash Storage host controller support and includes the core and host-specific UFS configuration menus when the base driver is enabled.

## Important APIs/Data Structures
- `menuconfig SCSI_UFSHCD` is a tristate option that controls whether the UFS host controller driver is built in, built as module `ufshcd`, or omitted.
- Dependencies require `SCSI`, `SCSI_DMA`, and RPMB compatibility through `depends on RPMB || !RPMB`.
- Selects `PM_DEVFREQ`, `DEVFREQ_GOV_SIMPLE_ONDEMAND`, and `NLS`, making these support facilities available for UFS.

## Control Flow
Kconfig exposes the UFS menu only when dependencies are satisfied. If `SCSI_UFSHCD` is selected, it sources `drivers/ufs/core/Kconfig` and `drivers/ufs/host/Kconfig`, allowing subordinate feature and vendor-controller options to appear.

## Dependencies
It depends on the SCSI core and DMA support and participates in optional RPMB configuration. The selected devfreq and NLS symbols are indirect build-time dependencies of the UFS core and host drivers.

## Integration Points
This file is the root configuration gate for every file under `drivers/ufs/core/` and `drivers/ufs/host/`. Its symbol is consumed by `sources/linux/drivers/ufs/Makefile` to include `core/` before `host/`.

## Risks
Changing dependencies or selected symbols can silently hide UFS drivers from configurations, break root-on-UFS systems, or change module/built-in ordering expectations. The help text explicitly warns against modular UFS when the root filesystem is on UFS storage.

## Test/Build Signals
Run Kconfig generation for `SCSI_UFSHCD=y`, `m`, and unset configurations. A valid enabled build should descend into both core and host Kconfig files and produce the `ufshcd` driver objects through the companion Makefile.
