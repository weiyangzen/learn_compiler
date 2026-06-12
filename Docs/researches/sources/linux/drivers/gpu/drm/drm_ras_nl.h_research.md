# Research: sources/linux/drivers/gpu/drm/drm_ras_nl.h

## Purpose

This generated internal header declares the DRM RAS Generic Netlink handlers and family object shared between the generated family definition and the hand-written RAS implementation.

## Important APIs/Data Structures

The header includes netlink/genetlink headers and `uapi/drm/drm_ras.h`. It declares `drm_ras_nl_list_nodes_dumpit()`, `drm_ras_nl_get_error_counter_doit()`, `drm_ras_nl_get_error_counter_dumpit()`, and the external `struct genl_family drm_ras_nl_family`.

## Control Flow

There is no runtime control flow in this header. It establishes the compile-time contract used by `drm_ras_nl.c`, `drm_ras.c`, and `drm_ras_genl_family.c`.

## Dependencies

The declarations depend on `struct sk_buff`, `struct netlink_callback`, `struct genl_info`, and `struct genl_family` from netlink headers, plus DRM RAS UAPI constants.

## Integration Points

`drm_ras_nl.c` consumes the handler prototypes for its split ops and defines the family object declared here. `drm_ras.c` implements the handlers. `drm_ras_genl_family.c` registers the declared family object.

## Risks

The file is generated from the DRM RAS YAML netlink spec, so hand edits can be overwritten or create mismatches with generated source. Any signature change must be reflected in all three implementation files.

## Test/Build Signals

The primary signal is successful compilation of the DRM RAS netlink files. Regeneration from `Documentation/netlink/specs/drm_ras.yaml` should reproduce compatible declarations.
