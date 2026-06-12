# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.c

## Purpose
`irq_service_dce80.c` implements DCE 8.0 IRQ source metadata. It uses legacy `DC_HPDn`, `DCPn`, and `CRTCn` register naming while reusing the DCE110 hardware source translator.

## Important APIs/Data Structures
Static function tables define HPD with `hpd1_ack`, HPD RX, page flip, vblank using `dce110_vblank_set`, vupdate, and dummy behavior. Macros produce HPD, HPDRX, PFLIP, VUPDATE, VBLANK, I2C, DP sink, GPIO, and underflow entries for `irq_source_info_dce80`. Construction is exposed by `dal_irq_service_dce80_create`.

## Control Flow
Construction initializes the generic IRQ service and assigns `irq_source_info_dce80` with `to_dal_irq_source_dce110`. Runtime enable/ack paths are table-driven. Supported HPD and vblank sources get custom behavior; unsupported sources route to shared dummy callbacks.

## Dependencies
It includes DM services/logging, DCE80 register/mask headers, VISLANDS source ids, DC types, and DCE110 shared IRQ helpers.

## Integration Points
DCE80 hardware initialization uses this service to connect the generic DAL IRQ layer to DCE8 register addresses and masks.

## Risks
The HPD and HPDRX macros use one-based register numbers and offset math similar to DCE60. Reusing the DCE110 translator assumes source-id compatibility. Register mask polarity must match hardware interrupt mask semantics.

## Test/Build Signals
Build signals include DCE80 register macro compatibility. Runtime signals include HPD, HPDRX, page flip, vupdate, and vblank interrupts on DCE8 hardware.
