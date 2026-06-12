# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_3_regs.h

## Purpose
This auto-generated header defines the MMIO register map for Gaudi `SIF_RTR_CTRL_3`, the fourth SIF router-control instance listed in this work item. It exists so driver code can address instance 3 with symbolic names instead of raw constants.

## Important APIs/Data Structures
The header exports only absolute-address macros.

Register families present:
- `PERM_SEL`.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*`.
- `SCRAM_*` and `RL_*` for HBM, PCI, and SRAM paths.
- `E2E_*` sizing and counter instrumentation, including per-HBM-channel wrap and count registers.
- `NL_*` non-linear bank selection, offset, and HBM port/channel selection tables.
- `RANGE_*_{AW,AR}_*` security and privilege windows.
- `RGL_BANK_ID_*` and `RGL_WDT`.

This macro inventory is structurally identical to the other `SIF_RTR_CTRL_*` headers, with only the instance prefix and address base changed.

## Control Flow
There is no C logic in the file. The inferred use pattern is:
1. Use the symbolic constants during instance-3 router initialization.
2. Load mapping and policy tables before enabling the block's runtime features.
3. Sample E2E counters and watchdog-related registers for diagnostics after traffic is active.

The sequencing is inferred from register naming conventions.

## Dependencies
- MMIO helpers.
- External bitfield definitions or hardware documentation.

The header is self-contained and has no includes.

## Integration Points
Likely integration points:
- Shared SIF router setup code that switches on instance number.
- Diagnostics that compare per-instance E2E counters across SIF routers.
- Security configuration code that writes AW/AR range windows for this specific instance.

Those integration points are inferred from the file's placement and repeated naming pattern.

## Risks
- Because instance 3 mirrors the other instances, using the wrong header can silently program the wrong hardware block.
- The wide table inventory increases risk of indexing mistakes in caller loops.
- Lack of field masks means bit-level mistakes cannot be localized within this file.

## Test/Build Signals
- Build signal: compile success shows that the instance-3 constants are available to consumers.
- Static signal: the register pattern aligns with the other `SIF_RTR_CTRL_*` maps, indicating consistent generation.
- Runtime signal: only hardware or simulation can verify instance-specific behavior such as mapping, range enforcement, and E2E counting.
- There is no unit-testable software logic here.
