# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.h

## Purpose
`bnxt_dcb.h` defines the small DCB-specific data structures, helper macros, constants, and init/free declarations used by the bnxt DCB implementation.

## Important APIs/Data Structures
`struct bnxt_dcb` represents a compact DCB state bundle with max TC, cached IEEE PFC/ETS pointers, DCBX capabilities, and default priority. The current `struct bnxt` embeds equivalent DCB fields under `CONFIG_BNXT_DCB`, so this structure is a local contract/reference rather than the active state object in the listed C file.

`struct bnxt_cos2bw_cfg` mirrors packed COS-to-bandwidth firmware fields. Its `struct_group_attr(cfg, __packed, ...)` member allows copying the packed portion directly into HWRM request/response arrays while keeping queue zero fields handled separately.

`struct bnxt_dscp2pri_entry` contains one DSCP-to-priority mapping record with DSCP value, mask, and priority.

Macros `BNXT_LLQ()` and `BNXT_CNPQ()` classify queue service profiles as lossless RoCE or lossy RoCE CNP. `BW_VALUE_UNIT_PERCENT1_100` marks bandwidth units for firmware min/max bandwidth fields. The header also declares `bnxt_dcb_init()` and `bnxt_dcb_free()`.

## Control Flow
The header contains no runtime flow. Its macros are used by `bnxt_dcb.c` while remapping queues and building HWRM queue configuration. The packed COS-to-bandwidth structure controls how queue bandwidth records are copied into command payloads.

## Dependencies
The header includes `<net/dcbnl.h>` for IEEE DCB structures and constants. It depends on HWRM queue service profile constants from the Broadcom hardware interface headers included by C files.

## Integration Points
`bnxt_dcb.c` includes this header to access queue classification and HWRM payload helpers. The public init/free declarations are called from broader driver setup and teardown paths. DCB queue profile macros integrate with `bp->q_info[]` from `struct bnxt`.

## Risks
The packed copy contract for `struct bnxt_cos2bw_cfg` is layout-sensitive. Changing padding or the grouped packed fields can misalign HWRM request data.

Queue profile macros compare against exact HWRM service-profile values. New firmware queue profiles would require updates if they should be treated as lossless or CNP queues.

## Test/Build Signals
Compile coverage with `CONFIG_BNXT_DCB` validates availability of DCB and HWRM constants. Runtime signals come indirectly through ETS/PFC programming, especially correct lossless queue remapping and COS bandwidth request formatting.
