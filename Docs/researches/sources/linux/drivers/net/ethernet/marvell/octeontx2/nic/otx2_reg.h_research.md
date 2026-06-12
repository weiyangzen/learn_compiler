# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_reg.h

## Purpose

`otx2_reg.h` defines RVU PF/VF, mailbox, NPA LF, NIX LF, LMT LF, and CN20K register offsets used by the NIC driver. It provides symbolic register-address macros consumed by common register access helpers and implementation files.

## Important APIs and Data Structures

The file is macro-only. Important register groups include PF mailbox/interrupt registers such as `RVU_PF_PFAF_MBOX0`, `RVU_PF_INT`, PF-VF mailbox/FLR/ME interrupt registers, VF mailbox and interrupt registers, CN20K mailbox address aliases, NPA aura/pool operation and interrupt registers, NIX LF configuration/stat/error/queue interrupt/completion interrupt registers, LMT line registers, and `RVU_PF_DISC`.

`RVU_FUNC_BLKADDR_SHIFT` and `RVU_FUNC_BLKADDR_MASK` define how logical block addresses are encoded in register offsets. `NPA_LFBASE`, `NIX_LFBASE`, and `LMT_LFBASE` use this encoding.

## Control Flow

Callers pass these macros to `otx2_read64`, `otx2_write64`, or `otx2_get_regaddr` from `otx2_common.h`. `otx2_get_regaddr` rewrites the encoded block address for runtime-selected NIX block, fixed NPA/CPT blocks, or RVUM default, then adds the offset to `nic->reg_base`.

PF code uses PF/VF mailbox and interrupt macros for AF mailbox setup, PF-VF mailbox forwarding, FLR/ME handling, MSI-X management, and PF usability checks. Queue code uses NIX/NPA macros for queue interrupts, stats, aura operations, CQ/SQ errors, and LMTST operations.

## Dependencies

The header includes `rvu_struct.h` for block type/address constants such as `BLKTYPE_NPA`, `BLKTYPE_NIX`, and related RVU definitions. It depends on users including an access layer that maps these symbolic offsets to actual MMIO addresses.

## Integration Points

`otx2_common.h` includes this file and provides the register accessor layer. `otx2_pf.c` uses PF/VF mailbox, interrupt, FLR, ME, NIX queue interrupt, and NIX debug register macros. Other queue and resource files outside this work item are expected to use NPA/NIX/LMT macros for datapath setup and teardown.

## Risks

Register offsets are hardware contracts. Any incorrect macro can cause writes to the wrong CSR, missed interrupts, mailbox failure, or resource corruption. The encoded block-address scheme requires callers to use `otx2_get_regaddr` rather than adding offsets directly to `reg_base`, except where code intentionally accesses PF-local registers.

CN20K mailbox aliases differ from older BAR mappings, so platform-specific mailbox setup must use the right macro set. Multi-register arrays use shifts in macro arguments; callers must pass bounded indexes.

## Test and Build Signals

Build signals are successful compilation of all register users. Runtime signals include PF usability detection through `RVU_PF_BLOCK_ADDRX_DISC`, working AF and VF mailbox interrupts, FLR/ME interrupt handling, NIX queue/CQ interrupt delivery, readable NIX stats/error registers, and successful NPA aura operations. Hardware bring-up and interrupt smoke tests are the strongest validation for this header.
