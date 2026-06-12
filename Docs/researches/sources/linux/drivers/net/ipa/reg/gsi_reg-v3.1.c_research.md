# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v3.1.c

## Purpose

This file defines the GSI register descriptor table for IPA/GSI hardware version 3.1. It maps GSI register IDs and field IDs to offsets, strides, and bit masks used by the generic register helper layer.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v3_1`.
- Builds a static `reg_array[]` indexed by GSI register IDs.
- Defines channel context descriptors such as `CH_C_CNTXT_0..3`, `CH_C_QOS`, and channel scratch registers with `0x80` channel stride.
- Defines event-ring descriptors such as `EV_CH_E_CNTXT_0..13`, event scratch, and event doorbell registers.
- Defines command, status, interrupt, error-log, and scratch descriptors including `GSI_STATUS`, `CH_CMD`, `EV_CH_CMD`, `GENERIC_CMD`, `CNTXT_*`, `ERROR_LOG`, and `CNTXT_SCRATCH_0`.

## Control Flow

- There is no executable control flow beyond static initialization.
- GSI runtime code selects `gsi_regs_v3_1` for matching hardware, then uses `reg()`, `reg_encode()`, `reg_decode()`, `reg_offset()`, and `reg_n_offset()` for MMIO access.
- Parameterized channel and event registers use the descriptor stride to compute per-channel offsets.

## Dependencies

- Includes `gsi_reg.h` for GSI register and field IDs.
- Includes `ipa_version.h` for `GSI_EE_AP`, used in execution-environment offset formulas.
- Includes `reg.h` for descriptor macros and `struct regs`.
- Uses Linux `BIT()` and `GENMASK()` helpers for field masks.

## Integration Points

- Consumed by GSI initialization and channel/event-ring management for IPA v3.1 platforms.
- Doorbell descriptors integrate with producer/consumer ring update paths.
- Interrupt descriptors integrate with GSI interrupt enable, mask, status, and clear paths.
- Error-log descriptors integrate with GSI fault diagnostics.

## Risks

- Offsets are hardware ABI values; any typo would make all GSI MMIO for v3.1 unreliable.
- Register IDs in `reg_array[]` must match the enum order in `gsi_reg.h`.
- Field masks are version-specific; using a newer mask on v3.1 could corrupt reserved bits.
- The AP execution-environment offset is baked into descriptors through `GSI_EE_AP`.

## Test/Build Signals

- Build signal is successful compilation of the descriptor array and exported `gsi_regs_v3_1`.
- Runtime signals include successful GSI channel allocation, event ring setup, doorbell writes, interrupt delivery, and readable error logs on v3.1 hardware.
- Warning signals from `reg()` or `reg_fmask()` indicate descriptor/index mismatch.
