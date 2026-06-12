# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/sdma1/irqsrcs_sdma1_4_0.h

## Purpose

This header defines SDMA1 4.0 interrupt source IDs. It mirrors the SDMA0 4.0 event set with an SDMA1-specific macro prefix so engine-specific interrupt code can distinguish the second DMA engine.

## Important APIs/Data Structures

- Macros follow `SDMA1_4_0__SRCID__NAME`.
- Events include atomic return done, atomic timeout, IB preempt, ECC, page fault/null/XNACK, trap, semaphore incomplete and wait-fail timeouts, SRAM ECC, preempt, VM hole, context empty, invalid doorbell, frozen, poll timeout, and SRBM write protection.
- Numeric IDs occupy the `0xD9` to `0xF7` range with the same values as SDMA0 4.0.

## Control Flow

There is no executable logic. SDMA1 interrupt dispatch matches incoming source IDs and routes to the SDMA1 ring, fault, preemption, RAS, or recovery path.

## Dependencies

The file has no includes and depends on SDMA1 4.0 source-number assignments. It assumes surrounding driver code already knows the interrupt belongs to SDMA1 rather than SDMA0.

## Integration Points

It integrates with AMDGPU SDMA1 ring scheduling, fence signaling, queue preemption, doorbell validation, VM fault reporting, ECC/RAS handling, and engine reset logic.

## Risks

Because SDMA0 and SDMA1 share numeric IDs, the engine instance must be tracked outside the source ID. Using SDMA0-prefixed constants in SDMA1 code may compile if separately defined dispatch tables are not enforced, but it weakens diagnostics and can misroute engine-specific recovery.

## Test/Build Signals

Build signal: SDMA1 4.0 code should compile with the `SDMA1_4_0__SRCID__*` names. Runtime signal: SDMA1 fence, trap, preemption, and VM fault tests should identify SDMA1 as the source engine while decoding the expected numeric source IDs.
