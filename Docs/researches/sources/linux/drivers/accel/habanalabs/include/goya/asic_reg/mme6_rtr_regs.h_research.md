# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme6_rtr_regs.h

## Purpose
This auto-generated header supplies the register map for the `MME6_RTR` block. It acts as the symbolic address reference for software that needs to configure the router serving MME instance 6.

## Important APIs/data structures
The interface consists of register-address macros.

- `mmMME6_RTR_HBW_*`: high-bandwidth read/write arbitration, maxima, and credit registers.
- `mmMME6_RTR_LBW_*`: low-bandwidth arbitration, maxima, and SRAM credit registers.
- `mmMME6_RTR_DBG_*`: debug arbitration controls.
- `mmMME6_RTR_SPLIT_COEF_*`, `SPLIT_CFG`, `SPLIT_RD_*`, `SPLIT_WR_*`: traffic split and timeout configuration.
- `mmMME6_RTR_HBW_RANGE_*`, `mmMME6_RTR_LBW_RANGE_*`: mask/base tables for route classification.
- `mmMME6_RTR_RGLTR`, `RGLTR_WR_RESULT`, `RGLTR_RD_RESULT`: regulation-related registers.
- `mmMME6_RTR_SCRAMB_EN`, `NON_LIN_SCRAMB`: scrambling support.

## Control flow
No executable control flow exists in the header. Its intended use pattern is:

1. Driver code chooses this file when targeting MME6.
2. Setup code writes policy registers for fairness, credits, and shaping.
3. Optional runtime tuning adjusts split/range tables for observed traffic.
4. Status reads provide evidence of whether the programmed policy is taking effect.

## Dependencies
- The `MME6_RTR` hardware block and its documented register semantics.
- Driver-side MMIO access helpers.
- External field-value knowledge, because shifts and masks are not declared here.

## Integration points
- Consumed inside the Goya accelerator stack for router programming.
- Exchangeable with the other `MME*_RTR` headers in generic per-instance logic.
- Supports the broader MME pipeline by controlling how requests leave or enter the compute engine through the fabric.

## Risks
- Instance confusion is the main practical risk because all five RTR headers share the same schema.
- Any attempted “cleanup” of generated typos like `WPLIT` would break compatibility with existing call sites.
- Address-only definitions provide no local validation of reserved bits or field widths.
- Hand edits are unsafe because regeneration will overwrite them.

## Test/build signals
- Compilation confirms only that call sites reference valid macro names.
- Hardware validation should inspect result and hit registers after programming arbitration/range state.
- The contiguous, repeated layout relative to sibling RTR headers signals a stable generated register template.
