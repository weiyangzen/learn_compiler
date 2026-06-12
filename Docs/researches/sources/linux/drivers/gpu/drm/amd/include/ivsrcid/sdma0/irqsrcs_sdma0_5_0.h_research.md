# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/sdma0/irqsrcs_sdma0_5_0.h

## Purpose

This header defines SDMA0 5.0 interrupt source IDs. It supplies the hardware vector numbers used by SDMA0 v5 handlers for completion, fault, timeout, preemption, and error events.

## Important APIs/Data Structures

- Macros follow `SDMA0_5_0__SRCID__NAME`.
- Source IDs match the familiar SDMA `0xD9` through `0xF7` range.
- Defined events include atomic return done, atomic timeout, IB preempt, ECC, page fault/null/XNACK, trap, semaphore incomplete and wait-fail timeout, SRAM ECC, preempt, VM hole, context empty, invalid doorbell, frozen, poll timeout, and SRBM write protection.

## Control Flow

The file has no control flow. Interrupt dispatch compares the SDMA0 source ID with these constants and invokes fence completion, trap, preemption, VM fault, ECC/RAS, or recovery handling.

## Dependencies

There are no includes. The constants depend on SDMA0 5.0 hardware numbering and should be selected only for matching SDMA IP versions.

## Integration Points

AMDGPU SDMA0 v5 ring management, command submission, fence signaling, queue preemption, VM fault classification, doorbell validation, ECC reporting, and reset handling use these definitions.

## Risks

The table is numerically very similar to SDMA0 4.0, but the version prefix matters for compile-time selection and documentation. Incorrect use can make logs and dispatch tables disagree with the active IP version. Mislabeling XNACK/page-null/page-fault events can obscure memory-management bugs.

## Test/Build Signals

Build signal: SDMA0 v5 interrupt code should compile with the `SDMA0_5_0__SRCID__*` names. Runtime signal: SDMA job completion, preemption, trap, and induced VM fault tests should decode through this table on SDMA0 5.0 hardware.
