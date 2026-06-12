# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pipe_crc_regs.h

## Purpose
This header defines pipe CRC control, expected-value, and result registers and generation-specific source-selection bitfields.

## Important APIs/Data Structures
Key macros include `PIPE_CRC_CTL`, `PIPE_CRC_ENABLE`, source masks/values for SKL, IVB, ILK, VLV, i9xx, and i8xx, expected CRC register macros such as `PIPE_CRC_EXP_GREEN`, `PIPE_CRC_EXP_BLUE`, IVB/HSW expected registers, and result register macros for pre-IVB, IVB, and HSW+ layouts.

## Control Flow
There is no executable flow. Runtime code selects the correct macros based on platform generation and writes/reads them through MMIO helpers.

## Dependencies
The header includes `intel_display_reg_defs.h` for MMIO and bitfield helpers.

## Integration Points
`intel_pipe_crc.c` uses these source-selection constants to configure CRC capture. IRQ/readout code elsewhere can use the result register definitions to collect CRC values.

## Risks
Several generations reuse offsets differently, and some IVB expected-register macros map through shared `_MMIO_PIPE` definitions. Any offset or mask mistake affects test CRC correctness or can touch the wrong display register.

## Test/Build Signals
Build signals are successful macro use in CRC code. Runtime signals are valid CRC capture in debugfs/IGT tests across pre-IVB, IVB/HSW, VLV, and SKL+ platforms.
