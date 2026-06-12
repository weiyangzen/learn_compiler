# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/sdma1/irqsrcs_sdma1_5_0.h

## Purpose
This header assigns symbolic names to SDMA1 5.0 interrupt source IDs. It is a hardware contract file: interrupt setup and dispatch code can compare an interrupt vector source ID against named SDMA conditions instead of using raw numeric values.

## Important APIs/Data Structures
The file contains no functions or C data structures. Its API surface is the `SDMA1_5_0__SRCID__...` macro set, covering atomic completion and timeout, IB preempt, ECC and SRAM ECC, VM fault/null/XNACK, trap, semaphore timeouts, run-list preempt, VM hole, context empty, invalid doorbell, frozen engine, SRBM poll timeout, and SRBM write protection events. The numeric range is mostly `217` through `247`, with gaps where this IP version has no named source.

## Control Flow
There is no executable control flow. Runtime flow is external: hardware emits an interrupt vector, the AMDGPU interrupt handler decodes the source ID, and consumers use these constants to classify the SDMA1 event.

## Dependencies
The header depends only on its include guard. It includes no other headers and defines plain preprocessor constants.

## Integration Points
The integration point is any SDMA1 5.0 interrupt registration or interrupt dispatch table that needs source IDs for copy-engine completion, preemption, fault, or error handling. The names distinguish SDMA1 from SDMA2 and SDMA3 headers even though many numeric IDs are shared.

## Risks
These constants must match the firmware/hardware interrupt vector table exactly. A wrong value can route a page fault, ECC event, or preemption notification to the wrong handler. The duplicate numeric pattern across SDMA instances is useful but also risky because using the SDMA2 or SDMA3 prefix in SDMA1-specific code can hide copy/paste mistakes.

## Test/Build Signals
Build coverage is compile-time only: consumers fail if a referenced macro is missing. Functional confidence comes from GPU interrupt tests or runtime logs that exercise SDMA atomic, page fault, preemption, and error paths and confirm the decoded source IDs match the expected SDMA1 events.
