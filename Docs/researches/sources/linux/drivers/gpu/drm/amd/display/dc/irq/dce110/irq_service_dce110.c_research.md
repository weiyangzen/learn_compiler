# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.c

## Purpose
`irq_service_dce110.c` implements IRQ source metadata and source-id translation for DCE 11.0 display hardware. It maps DAL IRQ sources to register enable/ack/status fields and converts hardware interrupt source ids into `dc_irq_source` values.

## Important APIs/Data Structures
Important functions include `hpd_ack`, `dal_irq_service_dummy_set`, `dal_irq_service_dummy_ack`, `dce110_vblank_set`, `to_dal_irq_source_dce110`, and `dal_irq_service_dce110_create`. Static `irq_source_info_funcs` objects define HPD, HPD RX, page flip, vblank, vupdate, and dummy behavior. Macros such as `hpd_int_entry`, `hpd_rx_int_entry`, `pflip_int_entry`, `vupdate_int_entry`, and `vblank_int_entry` populate `irq_source_info_dce110`.

## Control Flow
Construction allocates an IRQ service, calls `dal_irq_service_construct`, then assigns the DCE110 info table and service funcs. IRQ enable/ack flows go through generic DAL helpers unless a source has a custom callback. `hpd_ack` acknowledges HPD and flips interrupt polarity based on delayed HPD sense. `dce110_vblank_set` arms a timing generator vertical interrupt before enabling generic vblank.

## Dependencies
The file includes DM services, logging, DCE 11 register and mask headers, VISLANDS interrupt source ids, DC core types, and the DCE110 IRQ header. It depends on generic IRQ service helpers and `timing_generator` callbacks.

## Integration Points
Generic IRQ service code consumes `irq_source_info_dce110`. DC interrupt handling calls `to_dal_irq_source_dce110` to route hardware interrupts to DAL sources. Vblank setup integrates with `dc->current_state->res_ctx.pipe_ctx[*].stream_res.tg`.

## Risks
The source table and translation switch must stay aligned with hardware source ids and `DAL_IRQ_SOURCES_NUMBER`. HPD polarity toggling depends on correct sense status. `dce110_vblank_set` assumes a valid current state and TG for the pipe offset.

## Test/Build Signals
Build signals include register macro and source-id availability. Runtime signals include HPD/HPDRX interrupts, page flip interrupts, vblank enablement, dummy-source logging for unsupported IRQs, and correct mapping of VISLANDS source/ext ids.
