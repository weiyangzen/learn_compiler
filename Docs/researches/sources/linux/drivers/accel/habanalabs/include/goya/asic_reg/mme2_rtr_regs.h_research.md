# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme2_rtr_regs.h

## Purpose
This auto-generated header defines the MMIO register addresses for the `MME2_RTR` block, described as prototype `MME_RTR`. It is an address map only: each macro binds a symbolic router register name to a fixed offset in the Goya register space so driver code can program arbitration, credit, range, split, and scrambling behavior for MME instance 2.

## Important APIs/data structures
The file exports only preprocessor macros, with no functions or structs.

- `mmMME2_RTR_HBW_*`: high-bandwidth path registers for read request/response and write request/response arbitration, maximum arbitration weights, and credit caps.
- `mmMME2_RTR_LBW_*`: low-bandwidth path registers covering the same concepts plus SRAM credit control.
- `mmMME2_RTR_DBG_*`: debug arbitration controls and maxima.
- `mmMME2_RTR_SPLIT_*`: split coefficients, config, saturation, reset token, and timeout controls for read/write rate splitting.
- `mmMME2_RTR_HBW_RANGE_*` and `mmMME2_RTR_LBW_RANGE_*`: address range hit/mask/base tables used to classify routed traffic.
- `mmMME2_RTR_RGLTR*`: likely regulator or throttling result/control registers.
- `mmMME2_RTR_SCRAMB_EN` and `mmMME2_RTR_NON_LIN_SCRAMB`: traffic scrambling controls.

## Control flow
The header does not implement runtime control flow. Its implied programming flow is:

1. Driver code includes this file and computes MMIO writes from the symbolic register names.
2. Initialization code programs HBW/LBW arbitration and credit registers.
3. Optional policy code configures split coefficients, timeout behavior, and address range tables.
4. Diagnostics code may read range-hit or throttling result registers to inspect router behavior.

## Dependencies
This file is self-contained apart from normal C preprocessor inclusion. It depends conceptually on:

- The matching hardware block implementing the `MME2_RTR` register layout.
- Driver code elsewhere that performs `readl`/`writel` style access using these offsets.
- Companion mask headers, if any exist elsewhere, for field-level packing. This file itself does not define bitfields.

## Integration points
- Integrated by low-level HabanaLabs Goya driver code that targets the MME2 router instance.
- Paired by naming convention with the sibling instance headers `mme3_rtr_regs.h` through `mme6_rtr_regs.h`; the layout is identical except for the base address window.
- Likely used alongside broader MME/MMU/QM register headers when bringing up the accelerator datapath.

## Risks
- The file is marked auto-generated, so manual edits would be overwritten and could desynchronize from the hardware spec.
- There are no field masks here; consumers must know the bit layout from other sources, increasing the risk of incorrect literal values.
- A likely typo appears in `mmMME2_RTR_WPLIT_WR_TST_TOLEN`, which looks like it should belong to the `SPLIT` family. Code must match the emitted macro name exactly.
- Because this is instance-specific, using the wrong instance header would silently program a different router address window.

## Test/build signals
- Build signal: successful compilation only proves the macros exist and names are spelled correctly in callers.
- Runtime signal: correct behavior must be inferred from hardware bring-up, router traffic behavior, and reads from status/result registers such as `*_RANGE_HIT`, `*_RGLTR_WR_RESULT`, or `*_RGLTR_RD_RESULT`.
- Consistency signal: the register sequence and spacing mirror the other MME RTR instance headers, which suggests generation from a shared hardware description.
