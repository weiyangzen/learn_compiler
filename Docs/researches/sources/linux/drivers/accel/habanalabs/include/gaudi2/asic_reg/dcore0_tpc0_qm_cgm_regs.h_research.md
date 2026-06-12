# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_cgm_regs.h

## Purpose
Defines a minimal clock-gating manager surface for the TPC0 queue manager. With only `CFG`, `STS`, and `CFG1`, the block appears to be a narrow control or status island for enabling or observing QM-specific clock-gating behavior.

## Important APIs/Data Structures
The entire API is three registers: `mmDCORE0_TPC0_QM_CGM_CFG`, `mmDCORE0_TPC0_QM_CGM_STS`, and `mmDCORE0_TPC0_QM_CGM_CFG1`. The implied data structure is one tiny packed control or status tuple. The header exports 3 address macros over the range `0x400AD80`-`0x400AD88`; representative entries are `mmDCORE0_TPC0_QM_CGM_CFG`, `mmDCORE0_TPC0_QM_CGM_STS`, `mmDCORE0_TPC0_QM_CGM_CFG1`.

## Control Flow
Expected use is to write the primary configuration word, read status to confirm behavior, and apply any secondary tuning through `CFG1` if needed.

## Dependencies
Depends on higher-level QM power-management code and on field definitions that likely live elsewhere.

## Integration Points
Integrates with QM bring-up and power or performance management for TPC0.

## Risks
Because the block is tiny and opaque, the risk is mostly semantic: without nearby field macros or comments, callers may overfit to undocumented bit meanings.

## Test/Build Signals
Build signal is minimal. Runtime confirmation comes from consistent status after clock-gating configuration.
