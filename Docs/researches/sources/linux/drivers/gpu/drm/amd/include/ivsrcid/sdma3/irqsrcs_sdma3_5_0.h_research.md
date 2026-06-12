# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/sdma3/irqsrcs_sdma3_5_0.h

## Purpose
This header defines the symbolic interrupt source IDs for SDMA3 5.0. It is part of the AMDGPU hardware description layer for decoding interrupts from the third SDMA engine instance.

## Important APIs/Data Structures
The file exposes only macros. The `SDMA3_5_0__SRCID__...` definitions cover atomic completion and timeout, mid-IB preempt, ECC and SRAM ECC, UTCL2 page fault/null/XNACK outcomes, trap, semaphore timeout failures, run-list preempt, VM hole, context empty, invalid doorbell, frozen engine, SRBM read poll timeout, and SRBM write protection.

## Control Flow
There is no control flow in the header itself. It supports the external flow where the interrupt handler receives a source ID and maps it to an SDMA3 event category for handling or reporting.

## Dependencies
The file is standalone and protected by `__IRQSRCS_SDMA3_5_0_H__`. It includes no type definitions or external headers.

## Integration Points
Users are SDMA3 interrupt registration, dispatch, fault reporting, and recovery paths. The macros let multi-engine code keep SDMA3 naming separate from SDMA1 and SDMA2 while using the same hardware source numbering scheme.

## Risks
Interrupt source IDs are ABI-like hardware values. Incorrect IDs or wrong-instance macro use can misclassify faults or recovery signals. The header has comments documenting hexadecimal IDs and meanings; stale comments would be less harmful than stale numeric values, but they can still mislead diagnostics.

## Test/Build Signals
Builds catch missing macro references. Runtime signals should include SDMA3 interrupt decode logs, queue preemption behavior, and injected or naturally occurring fault/error handling that reaches the expected SDMA3 handler paths.
