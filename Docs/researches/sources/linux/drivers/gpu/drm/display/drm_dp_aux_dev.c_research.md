# Research: sources/linux/drivers/gpu/drm/display/drm_dp_aux_dev.c

## Purpose

This file implements the optional DisplayPort AUX character device interface. It creates `/dev/drm_dp_auxN` nodes that allow userspace to read and write DPCD register space through a registered `struct drm_dp_aux`.

## Important APIs/Data Structures

The central structure is `struct drm_dp_aux_dev`, containing an IDR index, `struct drm_dp_aux *`, device pointer, `kref`, and atomic use count. Global state includes `aux_idr`, `aux_idr_mutex`, `drm_dp_aux_dev_class`, and the dynamically allocated character-device major.

Important functions are `drm_dp_aux_register_devnode()`, `drm_dp_aux_unregister_devnode()`, `drm_dp_aux_dev_init()`, and `drm_dp_aux_dev_exit()`. File operations are `auxdev_open`, `auxdev_llseek`, `auxdev_read_iter`, `auxdev_write_iter`, and `auxdev_release`.

## Control Flow

Module init creates a device class, installs sysfs groups, and registers a character major. Registering an AUX devnode allocates a minor from the IDR and creates a device named `drm_dp_aux%d`. Opening a node takes a kref by minor and stores the aux-dev in `file->private_data`.

Reads and writes clamp offsets to a 1 MiB DPCD window, transfer in `DP_AUX_MAX_PAYLOAD_BYTES` chunks, stop for pending signals, and call `drm_dp_dpcd_read()` or `drm_dp_dpcd_write()`. Unregister removes the IDR entry, clears `aux->drm_dev`, drops the use count, waits for active I/O to drain, destroys the device node, and releases the registration reference.

## Dependencies

The file depends on Linux char device, device class, IDR, kref, atomic, wait-var, iterator, and uaccess APIs. It depends on DRM DP helper functions for DPCD access and is included when `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV` is selected.

## Integration Points

DP AUX providers call `drm_dp_aux_register_devnode()` and `drm_dp_aux_unregister_devnode()` as their AUX channels appear and disappear. `drm_display_helper_mod.c` initializes the class and major. Userspace integrates through `/dev/drm_dp_auxN` and the sysfs `name` attribute.

## Risks

The character device exposes arbitrary DPCD access, so lifetime and bounds handling are important. Unregister must wait for in-flight operations to avoid accessing an AUX channel after its DRM device disappears. The 1 MiB limit and payload chunking must remain aligned with DP DPCD/AUX constraints.

## Test/Build Signals

Build signals require `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV`. Runtime signals include creation of `/dev/drm_dp_auxN`, a readable `name` sysfs attribute, successful bounded reads/writes to DPCD offsets, `-ENODEV` after unregister, and clean module unload with the char major and class removed.
