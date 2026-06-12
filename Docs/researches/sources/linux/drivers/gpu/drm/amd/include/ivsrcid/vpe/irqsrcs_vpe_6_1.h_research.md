# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vpe/irqsrcs_vpe_6_1.h

## Purpose
This header defines VPE 6.1 interrupt source IDs. It maps VPE queue, fault, preemption, trap, atomic, timeout, and doorbell events to symbolic constants.

## Important APIs/Data Structures
The macro API includes source IDs `0` through `12`: atomic return done, trap, SRBM write protection, context empty, preempt, queue hang/command timeout, atomic timeout, SRBM read poll timeout, VM hole, MMHUB general NACK, MMHUB PRT NACK, invalid doorbell, and IB preempt. There are no functions or data structures.

## Control Flow
No executable flow exists in this header. It supports external interrupt dispatch, where a VPE interrupt vector source ID is decoded into queue progress, preemption, memory-fault, or error handling.

## Dependencies
The file is self-contained and protected by `__IRQSRCS_VPE_6_1_H__`.

## Integration Points
The definitions integrate with VPE queue management, preemption handling, VM/MMHUB fault reporting, doorbell validation, timeout recovery, and trap/error diagnostics.

## Risks
The source IDs are dense from `0` to `12`, making off-by-one mistakes especially damaging. Several events are error-only paths, so incorrect mappings may remain hidden until fault or timeout recovery is needed.

## Test/Build Signals
Compilation validates symbol availability. Runtime confidence comes from VPE workloads that trigger normal completion/progress interrupts, plus preemption, queue-hang, invalid-doorbell, and VM/MMHUB fault tests where available.
