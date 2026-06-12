# Research: sources/linux/net/psp/psp-nl-gen.h

## Purpose

`psp-nl-gen.h` is the generated YNL header for the PSP generic netlink family. It exposes generated policy/family declarations and prototypes for lock hooks and command handlers.

## Important APIs and Data Structures

The header declares `psp_keys_nl_policy`, `psp_nl_family`, multicast group indexes `PSP_NLGRP_MGMT` and `PSP_NLGRP_USE`, device/association lock helpers, unlock helper, and handler prototypes such as `psp_nl_dev_get_doit()`, `psp_nl_dev_set_doit()`, `psp_nl_key_rotate_doit()`, association commands, and stats commands.

## Control Flow

The header has no runtime flow. It is included by generated source and handwritten PSP code so the generic netlink operation table can call implementation functions with consistent prototypes.

## Dependencies

It depends on generic netlink headers and `uapi/linux/psp.h` for family names, versions, command IDs, and attribute IDs. It is generated from `Documentation/netlink/specs/psp.yaml`.

## Integration Points

`psp-nl-gen.c` defines the family and policies declared here. `psp_main.c` registers `psp_nl_family`. Handwritten PSP netlink files provide the declared handlers and locking hooks.

## Risks

Manual edits would be overwritten by regeneration and can desynchronize generated source, UAPI, and handlers. Any prototype drift breaks builds. Multicast group enum order must match the group array in `psp-nl-gen.c` and userspace expectations.

## Test and Build Signals

Build signals include no prototype mismatches between this header, `psp-nl-gen.c`, and handwritten handlers. Regeneration from the YAML spec should produce a stable diff when the spec has not changed.
