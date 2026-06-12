# Research: sources/linux/drivers/gpu/drm/xen/Kconfig

## Purpose
Adds Kconfig entries for the Xen DRM namespace and the para-virtualized DRM/KMS frontend driver used inside Xen guests.

## Important APIs/Data Structures
`DRM_XEN` is a bool umbrella symbol. `DRM_XEN_FRONTEND` is the user-visible tristate that selects DRM KMS helper support, video mode helpers, Xenbus frontend support, and Xen frontend page-directory shared-buffer support.

## Control Flow
Kconfig selection determines whether the Xen frontend sources are compiled as built-in, a module, or not at all. Enabling `DRM_XEN_FRONTEND` automatically enables its helper dependencies.

## Dependencies
The frontend depends on `XEN` and `DRM`, and selects `XEN_XENBUS_FRONTEND` plus `XEN_FRONT_PGDIR_SHBUF`, matching the source code's XenStore, event-channel, grant, and shared-buffer usage.

## Integration Points
This file is consumed by the DRM build system. Its symbol feeds `drivers/gpu/drm/xen/Makefile`, which builds `drm_xen_front.o`.

## Risks
Because helper symbols are selected, configuration errors are most likely from missing Xen/DRM base dependencies rather than missing subfeatures. Incorrectly enabling the driver on unsupported Xen page-size setups is still rejected at module init time.

## Test/Build Signals
Build signal is `CONFIG_DRM_XEN_FRONTEND=m/y` producing the Xen DRM frontend object. Runtime module init also requires a Xen domain with PV devices and matching Xen/kernel page sizes.
