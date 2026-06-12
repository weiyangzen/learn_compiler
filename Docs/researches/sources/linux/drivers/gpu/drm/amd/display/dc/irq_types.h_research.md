# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq_types.h

## Purpose
- Defines the DAL interrupt source namespace and basic interrupt configuration types used across AMD Display Core.
- Establishes enum ordering that must match the base driver and that generation-specific IRQ source tables index directly.

## Important APIs/Data Structures
- `enum dc_irq_source` lists invalid, HPD, HPD RX, I2C DDC, DP sink, timer, pflip, GPIO pad, underflow, DMCU/VBIOS, vupdate, vblank, vline0/1/2, DMCUB, DPCX TX PHY, and DCI2C RR sources.
- `DAL_IRQ_SOURCES_NUMBER` sizes per-generation `irq_source_info` arrays.
- `enum irq_type` aliases grouped base sources such as pflip, vupdate, vblank, vline, and underflow.
- `DAL_VALID_IRQ_SRC_NUM()` and `DAL_PFLIP_IRQ_SRC_NUM` encode source validation and pflip group sizing.
- `enum dc_interrupt_context`, `enum dc_interrupt_polarity`, `struct dc_timer_interrupt_params`, and `struct dc_interrupt_params` describe interrupt programming requests.
- `interrupt_handler`, `irq_handler_idx`, and `DAL_INVALID_IRQ_HANDLER_IDX` define handler registration identity types.

## Control Flow
- No executable flow is present; this file supplies constants and data shapes consumed by interrupt service tables and higher-level IRQ registration code.
- Generation-specific C files rely on contiguous enum groups, using arithmetic such as `DC_IRQ_SOURCE_HPD1 + reg_num` and `DC_IRQ_SOURCE_DC1_VLINE0 + reg_num`.

## Dependencies
- Includes `os_types.h` and forward-declares `struct dc_context`.
- The enum ordering depends on the external base-driver interrupt source contract noted in the file comment.

## Integration Points
- Used by common `irq_service.c`, all listed DCN IRQ service implementations, and display code that requests timers, hotplug, vblank, pflip, or vline interrupts.
- The DMCUB and DPCX/DCI2C additions provide integration points for firmware mailbox and newer PHY/I2C interrupt paths.

## Risks
- Reordering enum values would corrupt every enum-indexed IRQ source table and could route interrupts to wrong handlers.
- Adding sources requires updating `DAL_IRQ_SOURCES_NUMBER` users, dummy entries, and generation-specific support tables.
- Group-size assumptions, especially six-lane HPD/vblank/vline groups and pflip first/last values, must match hardware and callers.

## Test/Build Signals
- Broad display build coverage catches missing enum cases or array initializers after source additions.
- Runtime validation includes successful mapping and enabling of representative HPD, pflip, vblank, vline, DMCUB, and GPIO/underflow placeholder sources.
