# Research: sources/linux/drivers/gpu/drm/drm_ras_genl_family.c

## Purpose

This file provides a small registration wrapper for the DRM RAS Generic Netlink family. It tracks whether registration succeeded so the DRM exit path can safely call unregister.

## Important APIs/Data Structures

The file uses the generated `drm_ras_nl_family` object and a static `registered` boolean. Public functions are `drm_ras_genl_family_register()` and `drm_ras_genl_family_unregister()`.

## Control Flow

Registration clears `registered`, calls `genl_register_family(&drm_ras_nl_family)`, returns errors unchanged, and sets `registered` on success. Unregistration checks the boolean, calls `genl_unregister_family()`, and clears the flag.

## Dependencies

This file depends on Generic Netlink family registration and `drm_ras_nl.h`, which exposes the generated family object. Its public declarations come from `drm/drm_ras_genl_family.h`.

## Integration Points

The DRM core init path is expected to call `drm_ras_genl_family_register()`, and the DRM exit path calls `drm_ras_genl_family_unregister()`. The family object itself is defined in `drm_ras_nl.c`.

## Risks

The helper assumes register/unregister are each called in a controlled global init/exit sequence. The `registered` flag prevents unregistering an unregistered family, but it is not a concurrency primitive.

## Test/Build Signals

Build signals include successful linkage against `drm_ras_nl_family` and Generic Netlink APIs. Runtime signals include successful registration of the `drm_ras` family and clean module/core teardown without unregister warnings.
