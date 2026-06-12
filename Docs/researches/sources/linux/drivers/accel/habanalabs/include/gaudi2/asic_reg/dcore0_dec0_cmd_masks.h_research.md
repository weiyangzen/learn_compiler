# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_dec0_cmd_masks.h

## Purpose
This header defines bitfields for the `DCORE0_DEC0_CMD` register bank, a `VSI_CMD`-prototype block used to control and observe decoder command-buffer execution.

## Important APIs/data structures
- Identification: `SWREG0` exposes `SW_HW_VERSION` and `SW_HW_ID`; `SWREG1` exposes `SW_HW_BUILDDATE`.
- Interrupt routing/gating: `SWREG2` and `SWREG25` split external normal and abnormal interrupt source/gate masks.
- Command execution state: `SWREG3` execution count, `SWREG4/5` command execute address, `SWREG20/21` command-buffer execute address, `SWREG22` length, `SWREG26` execute ID.
- AXI accounting: `SWREG6` through `SWREG14` track total ARLEN/R/AR/RLAST/AWLEN/W/AW/WLAST/B traffic.
- Live handshake/state bits: `SWREG15` includes `SW_WORK_STATE` and AXI valid/ready snapshots.
- Control knobs: `SWREG16` start trigger, resets, abort mode, and clock-gate disables.
- Interrupt cause and enable: `SWREG17` and `SWREG18` include end-command, bus error, timeout, command error, abort, and jump bits.
- Timeout and command formatting: `SWREG19` timeout cycles/enable; `SWREG23` AXI IDs, max burst, and command swap mode.
- `SWREG24` ready command-buffer count and `SWREG64..67` dummy software scratch registers.

## Control flow
Likely usage pattern:
1. Read ID/build-date fields for compatibility.
2. Program command-buffer address, length, AXI IDs, burst policy, and optional timeout.
3. Set interrupt enables and clear/reset policy.
4. Trigger execution through `SWREG16`.
5. Poll or interrupt on `SWREG17`, and inspect AXI counters/state fields for debugging.

## Dependencies
- Register offsets are provided by `dcore0_dec0_cmd_regs.h`.
- Consumed by decoder command submission and error-handling logic.
- No other files in this work item define higher-level helper APIs for the block.

## Integration points
- Decoder firmware or kernel driver paths that submit command buffers.
- Timeout, reset, and abort recovery flows.
- Debug tooling that correlates AXI handshake snapshots and counters with command execution failures.

## Risks
- Several `SWREG` registers mix unrelated fields, so naive full-register writes can clobber control bits.
- The live AXI handshake bits in `SWREG15` are easy to misread as sticky counters.
- Scratch `SWREG64..67` look generic and should not be assumed safe for arbitrary use without broader context.

## Test/build signals
- Build signal: field macros should compile cleanly with consumers.
- Runtime signal: decoder command submission, timeout behavior, and interrupt delivery are the key validations.
- Failure analysis should confirm that `SWREG17` causes and `SWREG6..14` counters evolve consistently during traffic.
