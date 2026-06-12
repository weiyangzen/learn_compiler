# Research: sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_masks.h

## Purpose
`gaudi2_masks.h` collects reusable bit masks and field aliases for Gaudi2 registers. It condenses common queue-manager enable/stop/protection masks, engine-idle predicates, MMU/user-field masks, interrupt bit definitions, and a few convenience aliases into one header so implementation files can express hardware state checks and register programming without repeating raw literals.

## Important APIs/data structures
- Queue-manager masks dominate the header:
  - Error enable/stop masks: `QMAN_GLBL_ERR_CFG_MSG_EN_MASK`, `QMAN_GLBL_ERR_CFG_STOP_ON_ERR_EN_MASK`, `QMAN_GLBL_ERR_CFG1_*`
  - Trust/config masks: `QMAN_MAKE_TRUSTED`, `QMAN_MAKE_TRUSTED_TEST_MODE`, `QMAN_ENABLE`, `PDMA0_QMAN_ENABLE`, `PDMA1_QMAN_ENABLE`
  - Stop/flush aliases: `QM_GLBL_CFG1_*`, `QM_GLBL_CFG2_*`
- Idle-state masks provide a shorthand for polling or status validation: `QM_IDLE_MASK`, `QM_ARC_IDLE_MASK`, `MME_ARCH_IDLE_MASK`, `TPC_IDLE_MASK`, and `CGM_IDLE_MASK`.
- MMU and security-related helpers include `MMU_STATIC_MULTI_PAGE_SIZE_HOP4_PAGE_SIZE_MASK`, `STLB_HOP_CONFIGURATION_ONLY_LARGE_PAGE_MASK`, `AXUSER_HB_SEC_ASID_MASK`, `AXUSER_HB_SEC_MMBP_MASK`, and `MMUBP_ASID_MASK`.
- Device- or subsystem-specific masks cover PCIe FLR/MSI-X bits, MME accumulator interrupt causes, ROT halt bits, sync-manager SOB sign bits, and PCIe SEI interrupt indicators.

## Control flow
- The header itself has no executable flow, but it strongly influences how calling code branches and polls hardware.
- Status and idle masks are designed to be combined with read/poll loops elsewhere, allowing callers to test “all required idle bits set” using one constant rather than a bundle of individual fields.
- Field masks like `MMUBP_ASID_MASK` support read-modify-write control flow, where a caller updates only specific security or MMU-related subfields in a shared register.

## Dependencies
- Includes `../include/gaudi2/asic_reg/gaudi2_regs.h`, so all field shifts and masks come from the generated Gaudi2 register definitions.
- Uses generic kernel bit helpers and field macros such as `BIT`, `GENMASK`, and `REG_FIELD_MASK`.
- Several mask definitions rely on representative block register fields, assuming homologous layouts across engines, for example using `PDMA0_*`, `DCORE0_EDMA0_*`, `DCORE0_TPC0_*`, or `DCORE0_MME_CTRL_*` symbols as templates.

## Integration points
- `gaudi2_coresight_regs.h` includes this header, so even the coresight subsystem depends on it transitively for shared field helpers and access to generated register namespaces.
- Any Gaudi2 initialization, halt, reset, queue-management, MMU, or interrupt code can use these masks to program global QM behavior, check engine-idle state, or update protection bits.
- `gaudi2_coresight.c` directly uses `MMUBP_ASID_MASK` in ETR address-space programming, showing that this header participates in both performance/debug and core execution flows.

## Risks
- Representative-register reuse is convenient but brittle: if one engine family diverges from the template block’s bit layout, these shared masks become misleading.
- Some masks embed raw literals rather than purely symbolic fields, which makes intent less obvious and increases risk when hardware revisions shift bit assignments.
- Because these masks are reused across many subsystems, a mistaken definition can cause subtle misprogramming rather than obvious compile failures.
- Polling code that treats aggregate idle masks as complete truth can miss hardware-specific caveats not encoded in these constants.

## Test/build signals
- Build-time coverage is decent because the macros reference generated field names; renamed or removed fields will usually break compilation.
- Runtime verification is indirect and subsystem-specific: queue bring-up, stop/flush operations, idle polling, MMU trace programming, and interrupt handling all exercise these masks.
- The lack of executable logic means correctness is mostly inferred from stable behavior in consumers; failures will usually surface as timeout, non-idle, or bad-protection symptoms elsewhere rather than in this header itself.
