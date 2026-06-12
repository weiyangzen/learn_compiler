# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/sdma0/irqsrcs_sdma0_4_0.h

## Purpose

This header defines SDMA0 4.0 interrupt source IDs for DMA completion, trap, preemption, page-fault, ECC, semaphore, VM-hole, context, doorbell, frozen, poll-timeout, and SRBM-write-protection events.

## Important APIs/Data Structures

- Macros follow `SDMA0_4_0__SRCID__NAME`.
- The source IDs occupy the `0xD9` through `0xF7` range with gaps.
- Events include atomic return done, atomic timeout, IB preempt, ECC, page fault/null/XNACK, trap, semaphore incomplete/wait timeout, SRAM ECC, preempt, VM hole, context empty, invalid doorbell, frozen, poll timeout, and SRBM write protection.

## Control Flow

There is no executable code. SDMA0 interrupt handlers compare incoming source IDs to these constants, then complete fences, process traps, report faults/ECC, or trigger recovery.

## Dependencies

The file has no includes and depends on SDMA0 4.0 hardware source numbering. It is distinct from the SDMA1 4.0 header only by macro prefix.

## Integration Points

It integrates with AMDGPU SDMA0 ring scheduling, fence signaling, VM fault handling, RAS/ECC reporting, queue preemption, doorbell validation, and GPU reset/recovery decisions.

## Risks

The SDMA0 and SDMA1 4.0 files have matching numeric values but different prefixes; using the wrong prefix can select the wrong engine-specific path. Fault source IDs are close together, so off-by-one mistakes can misreport page-null, page-fault, and XNACK cases.

## Test/Build Signals

Build signal: SDMA0 4.0 code should resolve every referenced macro. Runtime signal: SDMA fence, trap, preemption, and page-fault tests should report the expected source IDs and engine instance.
