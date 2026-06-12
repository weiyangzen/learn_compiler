# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c

## Purpose
`irq_service_dce120.c` implements DCE 12.0 IRQ source metadata. It adapts the DCE110-style IRQ service to SOC15/DCE12 register base addressing while reusing the DCE110 source-id translator.

## Important APIs/Data Structures
The file defines HPD, HPD RX, page flip, vblank, vupdate, and dummy `irq_source_info_funcs`. `BASE`, `SRI`, and `IRQ_REG_ENTRY` build SOC15 register addresses and masks. The `irq_source_info_dce120` table maps DAL IRQ sources to HPD, HPDRX, PFLIP, VUPDATE, VBLANK, and dummy entries. Public construction is through `dal_irq_service_dce120_create`.

## Control Flow
Construction calls the generic IRQ service constructor and installs the DCE120 info table plus funcs. Enable/ack behavior is table-driven; HPD uses `hpd0_ack`, vblank uses the shared `dce110_vblank_set`, and unsupported entries use shared dummy callbacks. Hardware source translation is delegated to `to_dal_irq_source_dce110`.

## Dependencies
It includes DM services/logging, DCE120 and SOC15 register headers, Vega10 offsets, VISLANDS source ids, the DCE120 header, and the DCE110 helper header.

## Integration Points
This file plugs DCE12 register layout into the generic IRQ service. It shares logical source mapping with DCE110 while changing physical register address construction.

## Risks
SOC15 base/index macros must match DCE12 register definitions. Reusing DCE110 translation assumes compatible interrupt source ids. Missing or dummy entries for unsupported sources should be intentional and visible in logs.

## Test/Build Signals
Build signals include DCE12 register/mask macro compatibility. Runtime signals include HPD/HPDRX, page flip, vblank, and vupdate interrupt behavior on DCE12/Vega-era hardware.
