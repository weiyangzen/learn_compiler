# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_axuser_nonsecured_regs.h

## Purpose
This header defines the `non-secured` AXUSER policy bank for the MME queue manager. It configures transaction attributes for queue-manager accesses in the corresponding security domain.

## Important APIs/Data Structures
The register set is the standard 19-entry AXUSER template across 0x40CAB80 through 0x40CABCC: HBW ASID/MMU/ordering/snoop/reduction/atomic/QoS/protection/cache controls, read/write override words, and LBW coordinate/lock/reserved/override controls.

## Control Flow
There is no executable flow in the header. The implied runtime sequence is policy programming for the `non-secured` traffic path before producer/consumer queues or ARC operations issue memory transactions through this QM instance.

## Dependencies
There are no direct includes. Semantically the file depends on the main QM register map, because these attributes only have effect when queue-manager traffic is active.

## Integration Points
It integrates most directly with `dcore0_mme_qm_regs.h`, and it mirrors the same AXUSER layout used by `dcore0_mme_qm_arc_dup_eng_axuser_regs.h` and the other listed AXUSER banks.

## Risks
The main risk is domain confusion: programming the `non-secured` bank while traffic actually uses the other security path. ASID/protection mismatch can manifest as translation or privilege faults far from the original configuration write.

## Test/Build Signals
Strong runtime signals are domain-specific access tests and fabric traces that differentiate secured from non-secured transactions. At build time the file only contributes symbolic constants.

