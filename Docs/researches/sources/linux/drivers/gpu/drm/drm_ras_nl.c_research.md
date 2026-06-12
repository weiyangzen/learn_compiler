# Research: sources/linux/drivers/gpu/drm/drm_ras_nl.c

## Purpose

This generated file defines the DRM RAS Generic Netlink family, attribute policies, and split operation table. It maps UAPI commands to the handler functions implemented in `drm_ras.c`.

## Important APIs/Data Structures

The file defines two `nla_policy` arrays for `GET_ERROR_COUNTER`: one for single-counter `doit` requests requiring node ID and error ID, and one for dump requests requiring only node ID. `drm_ras_nl_ops` is the `struct genl_split_ops` array for `LIST_NODES` and `GET_ERROR_COUNTER`. `drm_ras_nl_family` is the exported `struct genl_family`.

## Control Flow

Generic Netlink dispatch uses the ops table: `DRM_RAS_CMD_LIST_NODES` supports dump only, `DRM_RAS_CMD_GET_ERROR_COUNTER` supports both doit and dump variants with different policies. All operations require admin permission and advertise their command capabilities.

## Dependencies

The file depends on netlink/genetlink headers, generated UAPI constants in `uapi/drm/drm_ras.h`, and handler declarations from `drm_ras_nl.h`. It is marked generated from `Documentation/netlink/specs/drm_ras.yaml`.

## Integration Points

`drm_ras_genl_family.c` registers and unregisters `drm_ras_nl_family`. The callbacks in `drm_ras.c` provide the actual RAS node and counter data. Userspace YNL/netlink clients discover the family name/version and issue the commands defined here.

## Risks

Because this is generated code, manual edits risk diverging from the YAML netlink spec. Policy mismatches between generated UAPI and handler expectations would cause either rejected valid requests or insufficient validation.

## Test/Build Signals

Build signals include successful generation-compatible compilation against current UAPI constants. Runtime tests should verify family discovery, admin-permission enforcement, list-node dumps, get-counter doit, get-counter dump, and policy rejection for wrong or missing attributes.
