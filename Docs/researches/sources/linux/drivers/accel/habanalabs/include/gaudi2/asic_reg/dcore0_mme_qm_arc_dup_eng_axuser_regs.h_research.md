# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_dup_eng_axuser_regs.h

## Purpose
This header defines AXUSER attributes for the queue-manager ARC duplication engine master interface. It applies the standard Gaudi2 HBW/LBW transaction-annotation template to the duplicate-engine traffic path.

## Important APIs/Data Structures
Its 19 macros cover ASID, MMU bypass, ordering, snoop, reduction, atomic, QoS, protection, cache, write/read override, and LBW lock/override registers across 0x40C9900 through 0x40C994C. The shape is identical to the other listed AXUSER register banks, which suggests shared programming helpers are likely.

## Control Flow
There is no internal control flow. Software programs these interface attributes during queue-manager ARC duplicate-engine setup, after which memory transactions inherit the configured metadata.

## Dependencies
The file stands alone syntactically. Semantically it depends on the duplicate-engine register map and the rest of the QM subsystem that produces traffic through this interface.

## Integration Points
It integrates directly with `dcore0_mme_qm_arc_dup_eng_regs.h` and indirectly with the broader QM register block. Its naming also aligns with the AXUSER banks in the secured/nonsecured QM, MME control, SBTE, WB, and sync-manager headers.

## Risks
Misconfigured security or cache policy is the primary risk. Because the register shape is reused across many blocks, a second risk is accidental cross-block configuration reuse with the wrong base address.

## Test/Build Signals
Good signals are interface-trace validation and fault-injection tests that confirm the duplicate engine emits the expected ASID, privilege, and override fields. Compilation alone gives little assurance.

