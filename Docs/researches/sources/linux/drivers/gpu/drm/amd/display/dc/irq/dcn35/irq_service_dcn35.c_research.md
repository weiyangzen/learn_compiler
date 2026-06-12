# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c

## Purpose
- Provides the Display Core IRQ service implementation for this DCN generation, translating hardware interrupt vector source/context IDs into the DAL `enum dc_irq_source` namespace and registering the per-source register programming metadata used by the common IRQ service.
- Covers hot-plug detect, HPD RX, page flip, vblank/vstartup, vertical-line, vupdate-no-lock, underflow placeholders, and generation-specific DMUB/DMCUB outbox or trace interrupt sources.
- Exposes a `dal_irq_service_*_create()` constructor so resource creation code can allocate the correct IRQ service for the ASIC family.

## Important APIs/Data Structures
- `to_dal_irq_source_*()` is the generation-specific IV source decoder used by `dal_irq_service_to_irq_source()` through `struct irq_service_funcs`.
- `struct irq_source_info` entries describe source ID, context ID, enable register/mask/value, ack register/mask/value, optional status register, and optional `irq_source_info_funcs` callbacks.
- `hpd_irq_info_funcs`, `hpd_rx_irq_info_funcs`, `pflip_irq_info_funcs`, `vblank_irq_info_funcs`, `vupdate_no_lock_irq_info_funcs`, and vertical-line/outbox function tables select generic set/ack behavior or the shared HPD ack helper.
- Register construction macros such as `SRI`, `SRI_DMUB`, `IRQ_REG_ENTRY`, and the `*_int_entry()` macros bind DAL sources to generated register-offset and mask headers.
- Dummy entries intentionally occupy unsupported DAL sources so callers get warning/assert behavior instead of accidentally touching unrelated registers.

## Control Flow
- Interrupt dispatch calls the service function table to map `(src_id, ext_id)` into a DAL source; generic HPD source IDs are further decoded by `ext_id` into HPD and HPD RX lanes.
- The constructor initializes or selects the static IRQ source table, calls `dal_irq_service_construct()` to attach the `dc_context`, then installs the source table and this generation's function table.
- `dal_irq_service_set()` and `dal_irq_service_ack()` later consume the table entries: sources with callbacks use those callbacks, while most sources use generic read/modify/write of enable and ack registers.
- HPD entries use `hpd0_ack()` so ack also flips interrupt polarity based on delayed sense state; most other entries leave `.ack` NULL and use generic ack writes.

## Dependencies
- Depends on `../irq_service.h`, the shared DCE110 HPD ack helper declaration, `dm_services.h` register access, logging macros, generated DCN offset/mask headers, ASIC IP base headers where present, and `ivsrcid/dcn/irqsrcs_dcn_1_0.h` IV source constants.
- Shares the DAL source numbering contract from `irq_types.h`; array indexes and `DC_IRQ_SOURCE_* + reg_num` arithmetic assume that enum order remains stable.

## Integration Points
- Instantiated by the display resource factory for the matching DCN ASIC and used by the DRM interrupt handler to translate hardware vectors into display-core events.
- Feeds the common IRQ service in `irq_service.c`, which performs the actual enable and ack register writes.
- HPD and HPD RX sources integrate with link detection and AUX/DP handling, while vblank, vline, vupdate, and pflip sources feed timing, page-flip, and stream programming flows.
- DMUB/DMCUB entries connect firmware mailbox readiness interrupts to the display microcontroller service path when this generation supports them.

## Risks
- A wrong IV source or context mapping sends interrupts to the wrong DAL source, which can break hotplug, page flips, vblank waits, or DMUB mailbox processing.
- Register base macros are generation-specific; using the wrong offset/mask header or base segment can write valid-looking bits to the wrong block.
- Dummy entries are safe placeholders only if unsupported sources are never expected by hardware; enabling one will warn/assert through the common service.
- HPD ack polarity handling depends on status register definitions matching the selected HPD block layout.

## Test/Build Signals
- Compile coverage for the matching DCN object checks that generated offset/mask symbols and constructor declarations are synchronized.
- Runtime smoke signals include HPD plug/unplug interrupts, HPD RX/AUX interrupts, pflip completion, vblank/vline interrupts, and DMUB/DMCUB outbox handling where present.
- Useful failure signals are `cannot find irq info table entry`, dummy set/ack warnings, missing hotplug events, stuck page flips, or repeated unacked outbox interrupts.

## Generation Notes
- Targets DCN 3.5.0 but uses `ctx->dcn_reg_offsets[seg]` for register base lookup, making the table populated at construction time rather than fully compile-time constant.
- Defines `dcn35_irq_init_part_1/part_2` macros that fill a mutable `irq_source_info_dcn35` array before common construction.
- Provides DMCUB outbox and VLINE0 coverage, with VLINE1 placeholders for unsupported higher sources.
