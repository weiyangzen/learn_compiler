# Research: sources/linux/drivers/gpu/drm/vkms/vkms_connector.h

## Purpose
Declares the VKMS connector wrapper type and connector helper APIs.

## Important APIs/Data Structures
Defines `struct vkms_connector` containing a base `struct drm_connector`. Provides `drm_connector_to_vkms_connector` container macro plus prototypes for `vkms_connector_init` and `vkms_trigger_connector_hotplug`.

## Control Flow
There is no runtime control flow in this header. It establishes the type conversion and function contract used by connector implementation and other VKMS components.

## Dependencies
Depends on `vkms_drv.h` for VKMS device declarations and DRM includes pulled through that header.

## Integration Points
Included by `vkms_connector.c` and `vkms_configfs.c`. The hotplug prototype is used when configfs changes connector status on an enabled device.

## Risks
The container macro assumes the input pointer is a `struct drm_connector` embedded in `struct vkms_connector`; misuse with unrelated connectors would produce invalid memory. The wrapper contains no additional state, so config-driven status must be found through the VKMS config model.

## Test/Build Signals
No build was run. Compile-time usage verifies macro/prototype compatibility across connector and configfs code.
