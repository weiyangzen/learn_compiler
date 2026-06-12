# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_dec0_cmd_regs.h

## Purpose
This header maps the `DCORE0_DEC0_CMD` MMIO bank, a 31-register software interface to the decoder command engine.

## Important APIs/data structures
- Sequential software registers `mmDCORE0_DEC0_CMD_SWREG0` through `SWREG26`.
- Additional scratch/extension registers `SWREG64` through `SWREG67`.
- Address span: `0x41E0000` through `0x41E010C`.
- The companion mask header shows these registers encode hardware ID, command-buffer addresses and lengths, AXI counters, control bits, interrupt causes/enables, timeout, and scratch values.

## Control flow
The bank is organized as a classic software command mailbox:
1. Populate command-buffer location and execution policy in the lower SWREGs.
2. Trigger execution through the control register defined in the mask header.
3. Read state, counters, and interrupt-cause registers to determine progress or failure.

## Dependencies
- Field meanings come from `dcore0_dec0_cmd_masks.h`.
- Consumed by DCORE0 decoder control code.
- Depends on surrounding MMIO infrastructure and any higher-level decoder scheduler in the driver.

## Integration points
- Decoder command submission.
- Decoder reset/abort/timeout handling.
- Diagnostic register dumps for command-engine failures.

## Risks
- Generic `SWREG` naming hides semantics; consuming code must use the mask header or symbolic wrappers to stay readable.
- The gap between `SWREG26` and `SWREG64` implies reserved hardware space that should not be accessed speculatively.

## Test/build signals
- Build signal: macro-only header.
- Runtime signal: command execution and interrupt paths must demonstrate correct register sequencing.
- Register dump tooling should translate `SWREG` numbers into the semantic fields from the mask header to be useful.
