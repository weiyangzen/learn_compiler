# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.c

## Purpose
`irq_service_dcn10.c` implements IRQ source metadata and hardware-source translation for DCN 1.0. It adapts the IRQ service to DCN OTG/HUBP/HPD register blocks and DCN-specific interrupt source ids.

## Important APIs/Data Structures
`to_dal_irq_source_dcn10` maps DCN source ids for OTG VSTARTUP, vertical interrupt0, vupdate-no-lock, HUBP flip, and HPD/HPDRX context ids to `dc_irq_source`. Static function tables cover HPD, HPD RX, page flip, vblank, vline0, vupdate-no-lock, and dummy behavior. SOC15-style `BASE`, `SRI`, and `IRQ_REG_ENTRY` macros build register metadata. `irq_source_info_dcn10` maps DAL sources to HPD, HPDRX, I2C, DP sink, PFLIP, GPIO, underflow, vupdate, vblank, and vline0 entries. Public construction is `dal_irq_service_dcn10_create`.

## Control Flow
Construction assigns the DCN10 info table and translator. Runtime dispatch first translates DCN interrupt source/context ids, then generic IRQ service code uses the table to enable or acknowledge the corresponding registers. Vblank maps to OTG VSTARTUP, vupdate maps to OTG global-sync no-lock events, page flip maps to HUBP surface flip interrupts, and vline0 maps to OTG vertical interrupt0.

## Dependencies
It includes DM services/logging, DCE110 shared dummy helpers, DCN 1.0 register offset and mask headers, SOC15/Vega10 offsets, DCN interrupt source ids, and the DCN10 header.

## Integration Points
This file is the bridge from DCN1 hardware interrupt blocks to generic DC IRQ handling. It supports timing generator vblank/vline sources, HUBP page flips, and HPD events consumed by link service.

## Risks
DCN10 maps only four PFLIP entries and marks PFLIP5/6 dummy, reflecting hardware limits. Vblank semantic mapping to VSTARTUP differs from DCE vertical interrupt registers. Source/context id mismatches can route HPD RX or vline events incorrectly.

## Test/Build Signals
Build signals include DCN1 register and irqsrc header compatibility. Runtime signals include correct HPD/HPDRX, HUBP page flip, OTG vstartup/vline0, and vupdate-no-lock interrupts on DCN1 hardware.
