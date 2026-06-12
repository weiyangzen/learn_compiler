# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_12_0_0.h

## Purpose

This header defines GFX 12.0.0 interrupt source IDs for graphics, SDMA, CP, RLC, GRBM, SQ, UTCL2, and memory access monitor events.

## Important APIs/Data Structures

- Macros follow `GFX_12_0_0__SRCID__NAME`.
- UTCL2 and memory monitor entries occupy low IDs: `UTCL2_FAULT`, `UTCL2_DATA_POISONING`, and `MEM_ACCES_MON`.
- SDMA entries cover source IDs `48` through `70` for trap, preemption, invalid doorbell, queue hang, page fault classes, ECC, frozen, semaphore failures, VM hole, and user fence.
- CP entries cover generic interrupt, PM4 errors, EOP, opcode/privilege faults, context state, poll timeout, preemption ACK, GPF, GDS allocation, ECC/FUE, compute query, and VM doorbell.
- Additional entries include RLC FED/data-poisoning, RLC streaming performance monitor, GRBM timeout/idle, and SQ interrupt.

## Control Flow

The header contains no functions. GFX 12.0.0 interrupt dispatch code uses these numeric constants to classify incoming IV entries and drive fence completion, fault reporting, preemption handling, or reset paths.

## Dependencies

It has no includes and depends on the GFX 12.0.0 hardware IV source allocation. The SPDX line identifies MIT licensing but does not affect compilation.

## Integration Points

AMDGPU GFX v12 interrupt handlers, SDMA handling, CP ring handling, VM fault and RAS reporting, queue timeout detection, and performance/idle monitoring integrate with these definitions.

## Risks

The constants are hardware-visible contracts; wrong values compile but can cause lost interrupts or incorrect fault attribution. GFX 12.0.0 differs from GFX 12.1.0 in some source names and extra entries, so sharing dispatch tables across versions requires care.

## Test/Build Signals

Build signal: GFX v12 code should resolve all expected source macros. Runtime signal: CP EOP/fence events, SDMA user fences, page fault interrupts, and GRBM/SQ events should be decoded to the names in this file during bring-up and fault testing.
