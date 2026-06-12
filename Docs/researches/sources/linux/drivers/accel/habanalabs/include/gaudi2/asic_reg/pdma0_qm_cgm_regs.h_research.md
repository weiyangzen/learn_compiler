# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_cgm_regs.h

## Purpose
This header defines the clock-gating manager registers for the `PDMA0_QM` queue manager block. It is the PDMA queue-manager equivalent of the NIC QMAN CGM header.

## Important APIs/Data Structures
The block exports three address macros: `mmPDMA0_QM_CGM_CFG`, `mmPDMA0_QM_CGM_STS`, and `mmPDMA0_QM_CGM_CFG1`. That small interface is enough to configure and inspect the queue manager's clock-gating state.

## Control Flow
The implied usage is write `CFG`/`CFG1` to choose gating behavior, then read `STS` to verify the block reached the desired low-power or active state. All sequencing is external to the header.

## Dependencies
This header complements the main PDMA queue-manager register map and `pdma0_qm_arc_aux_regs.h`. It is also part of the aggregated Gaudi2 register namespace.

## Integration Points
Power-management and bring-up paths for the PDMA queue manager integrate here. It is useful when software wants to manipulate QMAN clocking without reprogramming its full control surface.

## Risks
As with any CGM block, the risk is gating an active engine or assuming status reflects broader quiescence than it actually does. The tiny register surface also means software has limited direct visibility into why a transition failed.

## Test/Build Signals
Build signal is macro presence. Runtime evidence would be expected `STS` values during PDMA queue-manager idle/active transitions and continued correct queue-manager behavior after clock-gating changes.
