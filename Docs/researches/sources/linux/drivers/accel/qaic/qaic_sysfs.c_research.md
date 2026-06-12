# Research: sources/linux/drivers/accel/qaic/qaic_sysfs.c

## Purpose
Creates accelerator-visible sysfs state files for each DBC and emits uevents whenever a DBC state changes.

## Important APIs/Data Structures
`struct dbc_attribute` wraps a `device_attribute` with the owning DBC id and preformatted attribute name. The main entry points are `qaic_sysfs_init()`, `qaic_sysfs_remove()`, and `set_dbc_state()`.

## Control Flow
`qaic_sysfs_init()` allocates one `dbcN_state` attribute per DBC using drmm-managed memory and attaches them to the accel device kobject. `dbc_state_show()` reads the current state directly from `qdev->dbc[]`. `set_dbc_state()` updates the in-memory state, suppresses redundant transitions, and sends a `KOBJ_CHANGE` uevent with `DBC_ID` and `DBC_STATE` environment variables.

## Dependencies
Uses DRM-managed allocations, sysfs helpers, kobject uevents, and QAIC-local helpers/macros that translate from the QAIC DRM wrapper to the accel device.

## Integration Points
Initialized from `qaic_drv.c` after DRM registration. Other files call `set_dbc_state()` to publish changes: `qaic_control.c` when DBCs are assigned or deactivated, and `qaic_ssr.c` during SSR state transitions.

## Risks
The attribute array size scales with `qdev->num_dbc`; partial creation failure must unwind correctly or stale sysfs files remain. Uevents expose only numeric state, so user space must stay in sync with the DBC state enum.

## Test/Build Signals
Runtime signals are the presence of `dbc*_state` files under the accel device and `KOBJ_CHANGE` uevents during activation, deactivation, and SSR. There are no standalone tests in this file.
