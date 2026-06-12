# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/reg.h

## Purpose
This header defines CN20K RVU mailbox and NPC register offsets used by the AF driver. It adapts mailbox trigger/interrupt addresses and CN20K extended MCAM/KPM/NPC offsets to the generic RVU read/write helpers.

## Important APIs and Data Structures
- RVU mailbox register macros cover AF-to-PF, PF-to-AF, AF-to-VF, PF-to-VF, VF-to-PF, and VF-to-AF trigger and interrupt registers.
- `RVU_AF_BAR2_SEL`, `RVU_AF_BAR2_PFID`, `NIX_CINTX_INT_W1S()`, and `NIX_QINTX_CNT()` provide CN20K-specific or reused block offsets.
- NPC parser/KPM macros include `NPC_AF_INTFX_EXTRACTORX_CFG()`, `NPC_AF_INTFX_EXTRACTORX_LTX_CFG()`, `NPC_AF_KPMX_ENTRYX_CAMX()`, `NPC_AF_KPMX_ENTRYX_ACTION0()`, `NPC_AF_KPMX_ENTRYX_ACTION1()`, `NPC_AF_KPMX_ENTRY_DISX()`, `NPC_AF_KPM_PASS2_CFG`, and `NPC_AF_KPMX_PASS2_OFFSET()`.
- Extended MCAM macros such as `NPC_AF_CN20K_MCAMEX_BANKX_CAMX_*_EXT()`, `NPC_AF_CN20K_MCAMEX_BANKX_CFG_EXT()`, `NPC_AF_CN20K_MCAMEX_BANKX_ACTIONX_EXT()`, and `NPC_AF_CN20K_MCAMEX_BANKX_STAT_EXT()` encode bank, entry, CAM half, action, and stat register addressing.
- `NPC_AF_INTFX_MISS_ACTX()` defines interface miss-action register offsets.

## Control Flow
The header is purely declarative. `mbox.c` uses the mailbox register offsets during setup and send operations. `cn20k/npc.c` uses the NPC/KPM/MCAM offsets while programming parser profiles, MCAM match/action words, priority/enable state, stats, and section key type.

## Dependencies
It includes `../rvu.h` and `../rvu_reg.h` for core RVU register definitions, block identifiers, and access helpers. It depends on kernel bit macros such as `BIT_ULL()` and fixed-width integer types through those headers.

## Integration Points
`cn20k/reg.h` integrates CN20K-specific hardware layout with generic driver code. The mailbox setup path in `mbox.c` selects trigger registers from this file when `is_cn20k(pdev)` is true. CN20K NPC code relies on these macros for all extended MCAM and parser-profile MMIO writes.

## Risks
- Register offsets are hard-coded hardware ABI. Any incorrect shift, OR, or base offset produces silent MMIO access to the wrong register.
- `RVU_MBOX_AF_VFAF_INT_ENA_W1C(a)` is defined twice identically; this is low immediate risk but indicates duplication.
- Several macros use GNU statement expressions returning `u64`; portability outside the kernel/GNU C environment is not intended.
- Similar names for `VFAF1_IN_ENA` versus `VFAF1_INT_ENA` make typo-based integration errors plausible.

## Test/Build Signals
Build success validates macro syntax and include dependencies. Real validation requires CN20K hardware register access: mailbox interrupts must trigger the expected peer, KPM/parser programming must parse packets correctly, MCAM read/write/copy operations must round-trip, and stats/enable registers must affect the intended entries.
