# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_dup_eng_regs.h

## Purpose
This header maps the ARC duplication engine register bank for the MME queue manager. It contains address tables for duplicated TPC/MME/NIC engines plus many ARC CID-offset or indexed routing registers that let the ARC steer replicated work to downstream engines.

## Important APIs/Data Structures
The file exports 276 contiguous register addresses from 0x40C9000 through 0x40C96B0. The named groups begin with `DUP_TPC_ENG_ADDR_*`, `DUP_MME_ENG_ADDR_*`, and `DUP_NIC_ENG_ADDR_*`, then continue into a long indexed tail ending in `ARC_CID_OFFSET_<n>`, indicating routing/replication lookup tables rather than single-purpose knobs.

## Control Flow
The implied flow is table programming: software or firmware writes destination engine addresses and ARC CID offsets into this bank, then the queue-manager ARC uses the programmed tables while dispatching duplicated work.

## Dependencies
No direct includes exist. The meaningful dependencies are the ARC auxiliary controls that boot the ARC and the main QM block that feeds work into it.

## Integration Points
This file integrates with `dcore0_mme_qm_arc_aux_regs.h`, `dcore0_mme_qm_arc_dup_eng_axuser_regs.h`, and `dcore0_mme_qm_regs.h`.

## Risks
Table-driven hardware is vulnerable to off-by-one indexing and stale-route programming. Because the file mixes multiple engine classes in one contiguous space, cross-target misrouting is also a realistic failure mode.

## Test/Build Signals
Useful signals are dispatch tests that confirm replicated work lands on the intended TPC/MME/NIC destinations and register dumps showing stable CID-offset tables. Build-time checks remain shallow.

