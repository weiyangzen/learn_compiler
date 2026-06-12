# Research: sources/linux/drivers/gpu/drm/vkms/vkms_config.h

## Purpose
Declares the VKMS configuration model and its API for building a DRM topology before creating a live VKMS device.

## Important APIs/Data Structures
Defines `struct vkms_config` with device name, lists of planes/CRTCs/encoders/connectors, and a live `vkms_device` pointer. Defines per-object config structs with list links, backpointers, possible-link xarrays, user-visible properties such as plane type, default color pipeline, CRTC writeback, and connector status, plus internal runtime object pointers. Provides iteration macros for object lists and possible-link xarrays. Declares all create/destroy, validation, attach/detach, lookup, and accessor functions.

## Control Flow
As a header, it contains inline accessors and macros rather than full control flow. The expected lifecycle is create config, create topology objects, attach possible links, validate, instantiate with `vkms_create`, optionally destroy live device with `vkms_destroy`, then free config.

## Dependencies
Depends on Linux list/xarray/type helpers, DRM connector status enums, and `vkms_drv.h` for VKMS runtime struct declarations and constants.

## Integration Points
Included by `vkms_config.c`, `vkms_configfs.c`, `vkms_drv.c`, `vkms_connector.c`, and the config KUnit tests. The API is the contract between configfs/module parameters and driver object initialization.

## Risks
Internal runtime pointers are documented as temporary and unmanaged by the config object; using them outside creation/destruction flow risks stale references. Inline setters do not validate values beyond type assignment, so callers must run `vkms_config_is_valid` before creating a device.

## Test/Build Signals
No build was run. Compile-time users validate prototype compatibility, and `vkms_config_test.c` exercises the exported API and iteration macros when KUnit tests are enabled.
