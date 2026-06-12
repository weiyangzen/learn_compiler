# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme5_rtr_regs.h

## Purpose
This file defines the auto-generated register offsets for the `MME5_RTR` hardware router. It gives the driver a symbolic address map for configuring routing fairness, bandwidth partitioning, traffic classification, and debug visibility for MME instance 5.

## Important APIs/data structures
Only preprocessor constants are present.

- `mmMME5_RTR_HBW_RD_RQ_*`, `HBW_RD_RS_*`, `HBW_WR_RQ_*`, `HBW_WR_RS_*`: directional arbitration controls on the high-bandwidth interconnect.
- `mmMME5_RTR_HBW_*_MAX`, `HBW_*_MAX_CREDIT`: tuning of arbitration and outstanding request limits.
- `mmMME5_RTR_LBW_*`: low-bandwidth equivalents plus `LBW_SRAM_MAX_CREDIT`.
- `mmMME5_RTR_DBG_*`: debug arbitration configuration.
- `mmMME5_RTR_SPLIT_*`: split coefficients, config, saturation, token reset, and timeouts.
- `mmMME5_RTR_HBW_RANGE_*` and `LBW_RANGE_*`: range match programming tables.
- `mmMME5_RTR_RGLTR*`: regulation output/control registers.
- `mmMME5_RTR_SCRAMB_EN`, `NON_LIN_SCRAMB`: scramble features.

## Control flow
The header has no functions. Implied runtime sequencing is:

1. Include the header for MME5-specific routing.
2. Program arbitration and credit limits during device initialization.
3. Optionally configure split and range logic for workload-specific traffic shaping.
4. Read diagnostic registers when validating behavior or investigating fabric issues.

## Dependencies
- Goya hardware implementing the MME5 router block.
- Low-level driver routines that perform register IO.
- Callers that know the bit encodings of each register, because this file exposes addresses only.

## Integration points
- Part of the ASIC register namespace used by the Linux HabanaLabs driver.
- Intended for shared logic that targets multiple MME router instances by swapping the register family prefix.
- Likely coordinated with MME execution registers and MMU/QM configuration to deliver correct end-to-end datapath behavior.

## Risks
- Mistaking this instance for another can redirect writes to the wrong router with no compile-time warning.
- Missing field masks increase the chance of undocumented or stale literal values in caller code.
- Generated naming anomalies such as `WPLIT` reduce readability and can invite accidental “fixes” that break builds.
- Manual edits are not durable because the file explicitly states it is auto-generated.

## Test/build signals
- Build signal: dependent code compiles if macro names match.
- Runtime signal: hardware behavior, especially range-hit and throttling-result registers, must be checked to validate configuration.
- Cross-instance uniformity with `mme2/3/4/6_rtr_regs.h` is a strong sign of a generated, canonical layout.
