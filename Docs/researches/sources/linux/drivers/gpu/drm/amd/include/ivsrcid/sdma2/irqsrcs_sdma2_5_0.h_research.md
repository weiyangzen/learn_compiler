# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/sdma2/irqsrcs_sdma2_5_0.h

## Purpose
This header names the interrupt source IDs for the SDMA2 5.0 engine. It lets driver code refer to SDMA2 interrupt causes through stable macros rather than raw vector numbers.

## Important APIs/Data Structures
There are no functions or structs. The important API is the set of `SDMA2_5_0__SRCID__...` macros for atomic return done, atomic timeout, IB preempt, ECC, page fault, page null, XNACK, trap, semaphore timeout conditions, SRAM ECC, SDMA preempt, VM hole, context empty, invalid doorbell, frozen engine, SRBM poll timeout, and SRBM write protection.

## Control Flow
The file has no executable flow. It participates in interrupt control flow when an interrupt handler or registration table matches an interrupt vector source ID against one of these definitions.

## Dependencies
The header is self-contained and guarded by `__IRQSRCS_SDMA2_5_0_H__`. It has no include dependencies and uses only preprocessor definitions.

## Integration Points
The macros integrate with SDMA2-specific interrupt enablement, interrupt decoding, and diagnostic paths. They are especially relevant for queue preemption, VM fault reporting, ECC handling, invalid doorbell detection, and timeout/frozen-engine recovery.

## Risks
The values are hardware ABI values; changing them without a matching hardware definition would break interrupt decoding. Because the values mirror SDMA1 and SDMA3 source IDs, instance-prefix mistakes are easy to miss in review even when the numeric behavior still appears plausible.

## Test/Build Signals
Compilation verifies that consumers can see the macros. Runtime validation requires exercising SDMA2 queue work, page fault/error injection where available, and preemption or reset paths, then checking that interrupt logs identify the expected SDMA2 source IDs.
