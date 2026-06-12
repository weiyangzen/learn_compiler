# Research: sources/linux/drivers/ufs/core/ufs-hwmon.c

## Purpose
`ufs-hwmon.c` exposes UFS device temperature and temperature-event controls through the Linux hwmon subsystem.

## Important APIs/Data Structures
- Public APIs: `ufs_hwmon_probe()`, `ufs_hwmon_remove()`, and `ufs_hwmon_notify_event()`.
- `struct ufs_hwmon_data` stores the `struct ufs_hba *` and supported exception-event mask.
- `hwmon_ops` provides `.is_visible`, `.read`, and `.write` for one temp channel with enable, input, critical, and low-critical attributes.

## Control Flow
- Probe allocates `ufs_hwmon_data`, registers a hwmon device named `ufs`, and stores the returned device in `hba->hwmon_device`.
- Reads take `host_sem`, reject user access during shutdown, runtime-resume the UFS device, and query UFS attributes for enable state or temperatures.
- Writes only accept `hwmon_temp_enable` with values 0 or 1, then update the UFS user exception-event mask to enable or disable urgent temperature events.
- Remove unregisters the hwmon device and frees private data. Notify emits hwmon min/max alarm events when UFS exception masks report high or low temperature.

## Dependencies
Depends on Linux hwmon, units conversion, UFS query attribute helpers, UFS exception-event masks, and runtime PM wrappers from `ufshcd-priv.h`.

## Integration Points
Integrated via `ufshcd-priv.h` wrappers and optional `CONFIG_SCSI_UFS_HWMON` object inclusion. It bridges UFS exception-event handling and standard hwmon userspace consumers.

## Risks
Temperature raw values are converted as `(value - 80) * 1000`; unexpected device encoding or zero values are treated as `-ENODATA`. User writes alter exception-event masks, so they must coexist with driver masks in `ufshcd_update_ee_usr_mask()`.

## Test/Build Signals
Builds when `CONFIG_SCSI_UFS_HWMON` is enabled. Runtime signals include a registered `ufs` hwmon device, readable temp attributes, writable temp enable, and alarm notifications when `MASK_EE_TOO_HIGH_TEMP` or `MASK_EE_TOO_LOW_TEMP` occurs.
