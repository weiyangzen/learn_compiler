# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.c

## Purpose
`irq_service_dce60.c` implements IRQ metadata and source-id translation for older DCE 6.0 hardware. It uses legacy register names and a DCE60-specific vblank register path while sharing dummy and vblank helper logic from DCE110 where applicable.

## Important APIs/Data Structures
The file defines DCE60 VISLANDS vblank source ids, IRQ source function tables for HPD, HPD RX, page flip, vblank, DCE60 vblank, and dummy entries. Macros populate `irq_source_info_dce60` for HPD/HPDRX, PFLIP, VUPDATE, VBLANK, I2C, DP sink, GPIO, underflow, and dummy sources. Public functions are `to_dal_irq_source_dce60` and `dal_irq_service_dce60_create`.

## Control Flow
Construction installs the DCE60 source table and translator. Source translation maps DCE60 vblank, vupdate, page flip, and HPD/HPDRX source/ext ids into DAL IRQ sources. HPD uses `hpd1_ack`; DCE60 vblank table entries use a no-op set/ack table rather than the DCE110 vblank set function.

## Dependencies
It includes Linux slab allocation, DM services, logging, DCE60 register/mask headers, VISLANDS source ids, DC types, and DCE110 helper declarations.

## Integration Points
The Makefile includes this object only under `CONFIG_DRM_AMD_DC_SI`. It integrates legacy Southern Islands style IRQ registers with the generic DAL IRQ service.

## Risks
HPD table indexing starts from `DC_IRQ_SOURCE_INVALID + reg_num` and HPDRX from `DC_IRQ_SOURCE_HPD6 + reg_num`, unlike newer zero-based macros; off-by-one changes are risky. DCE60 vblank uses LB registers, so copying newer CRTC/OTG behavior would be wrong.

## Test/Build Signals
Build signals require SI configuration and DCE60 register definitions. Runtime signals include HPD, HPDRX, page flip, vupdate, and vblank interrupts on DCE6 hardware without dummy callback errors for supported sources.
