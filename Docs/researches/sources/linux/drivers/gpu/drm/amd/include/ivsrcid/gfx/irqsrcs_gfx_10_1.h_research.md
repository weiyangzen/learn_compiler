# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_10_1.h

## Purpose

This header defines GFX 10.1 graphics interrupt source IDs for command processor, GRBM, RLC, SQ, and related graphics events.

## Important APIs/Data Structures

- Macros follow `GFX_10_1__SRCID__NAME`.
- Command processor events include ring/IB interrupt packets, PM4 reserved-bit errors, end-of-pipe, bad opcode, privileged access faults, wait-memory semaphore faults, context empty/busy, poll timeout, preemption ACK, GPF, GDS allocation, ECC/FUE, compute query status, and VM doorbell.
- Other entries include `RLC_STRM_PERF_MONITOR_INTERRUPT`, `GRBM_RD_TIMEOUT_ERROR`, `GRBM_REG_GUI_IDLE`, and `SQ_INTERRUPT_ID`.
- `CP_GENERIC_INT` and `CP_IB1_INTERRUPT_PKT` both use source ID `177`, reflecting an aliasing/shared-vector contract.

## Control Flow

There is no executable logic. Graphics interrupt handlers match incoming IV source IDs to these macros and then run the relevant completion, fault, preemption, or error path.

## Dependencies

The file has no includes and depends on the GFX 10.1 hardware IV source numbering. It is meaningful only when selected by GFX 10.1 ASIC support code.

## Integration Points

AMDGPU graphics ring interrupt handling, fence signaling, CP fault decoding, preemption, VM fault-related handling, ECC/RAS reporting, and idle/performance monitor paths consume these source IDs.

## Risks

Alias values require consumers to understand context or higher-level dispatch rules. Incorrect constants can silently misclassify GPU hangs, fences, faults, or ECC events. The header does not define SDMA event IDs for newer integrated GFX vectors, so version-specific consumers must include the right source table.

## Test/Build Signals

Build signal: GFX 10.1 interrupt code should compile with all referenced source IDs. Runtime signal: CP interrupt packets should signal fences, EOP should complete work, and error paths should log the expected source IDs during fault injection or GPU reset testing.
