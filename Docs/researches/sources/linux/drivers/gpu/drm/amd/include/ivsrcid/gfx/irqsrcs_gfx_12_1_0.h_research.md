# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_12_1_0.h

## Purpose

This header defines interrupt source IDs for GFX 12.1.0 hardware. It documents graphics and SDMA vector numbers used by interrupt dispatch and fault handling on that generation.

## Important APIs/Data Structures

- Macros follow `GFX_12_1_0__SRCID__NAME`.
- UTCL2 entries distinguish fault, retry, and data-poisoning events.
- SDMA entries include atomic completion, trap, SRBM write protection, context empty, preemption, IB preemption, invalid doorbell, queue hang, atomic/poll/page timeouts, page null/fault, invalid address, ECC, frozen, SRAM ECC, semaphore timeouts, invalid ring-buffer pointer, BE exception, and user fence.
- CP entries include RB/IB interrupt packets, DMA watch, PM4 errors, EOP, opcode/privilege faults, semaphore faults, context state, poll timeout, signal incomplete, preemption ACK, GPF, GDS allocation, ECC/FUE, VM doorbell, suspend/resume completion, RLC streaming performance monitor, GRBM events, and SQ interrupt.

## Control Flow

There is no code in this file. GFX 12.1.0 interrupt handlers compare incoming source IDs against these macros and select completion, scheduling, fault, RAS, or reset paths.

## Dependencies

The file has no includes. It relies on the GFX 12.1.0 hardware IV source table and on consumers preserving exact spellings, including typo-preserving macro names such as suspend request wording.

## Integration Points

It integrates with GFX v12.1 command submission, SDMA queues, user fences, preemption, VM fault handling, ECC/RAS handling, queue hang detection, suspend/resume signaling, and GRBM/SQ diagnostics.

## Risks

This table is close to but not identical to GFX 12.0.0. Version mixups can mis-handle user fences, invalid-address conditions, or suspend/resume interrupts. Reused numeric neighborhoods require dispatch code to select the header for the exact ASIC version.

## Test/Build Signals

Build signal: GFX 12.1.0 handlers should compile with all referenced macros. Runtime signal: fence completion, SDMA fault injection, preemption, suspend/resume completion, and ECC/page-fault events should decode to the expected source IDs from this file.
