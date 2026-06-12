# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_9_0.h

## Purpose

This header defines GFX 9.0 graphics interrupt source IDs for command processor, RLC, GRBM, and SQ events.

## Important APIs/Data Structures

- Macros follow `GFX_9_0__SRCID__NAME`.
- CP entries include RB/IB interrupt packets, PM4 reserved-bit errors, EOP, bad opcode, privilege faults, wait-memory semaphore fault, context empty/busy, poll timeout, signal incomplete, preemption ACK, GPF, GDS allocation error, ECC/FUE, compute query status, and VM doorbell.
- Non-CP entries include `RLC_STRM_PERF_MONITOR_INTERRUPT`, `GRBM_RD_TIMEOUT_ERROR`, `GRBM_REG_GUI_IDLE`, and `SQ_INTERRUPT_ID`.

## Control Flow

There is no runtime logic. GFX 9 interrupt dispatch compares hardware IV source IDs with these macros and executes the corresponding fence, completion, fault, or diagnostic handler.

## Dependencies

The file has no includes and depends on the GFX 9.0 hardware IV source-number contract. It is selected by ASIC-specific GFX 9 driver code.

## Integration Points

AMDGPU GFX 9 ring interrupt handling, fence completion, command processor fault reporting, preemption acknowledgement, ECC/RAS handling, GRBM idle/timeout reporting, and SQ debug events use these definitions.

## Risks

The header is small but critical: wrong values cause lost fences or incorrect GPU fault classification. Newer GFX generations add SDMA and UTCL2 source IDs not represented here, so dispatch code must not use this table for later generations.

## Test/Build Signals

Build signal: GFX 9 interrupt code should resolve all referenced source macros. Runtime signal: CP interrupt packet and EOP paths should signal fences, while injected PM4/privilege faults should report the expected source IDs.
