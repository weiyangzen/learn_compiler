# Research: sources/linux/include/linux/reset/bcm63xx_pmb.h

## Purpose
This header provides inline helpers for Broadcom BCM63xx Processor Monitor Bus operations shared by SMP and reset code. It defines PMB master register offsets, command/status bits, and read/write helpers.

## Important APIs/data structures
Macros define PMB registers `PMB_CTRL`, `PMB_WR_DATA`, `PMB_TIMEOUT`, `PMB_RD_DATA`, control bits such as `PMC_PMBM_START`, `PMC_PMBM_TIMEOUT`, `PMC_PMBM_SLAVE_ERR`, `PMC_PMBM_BUSY`, and operation bits `PMC_PMBM_READ`/`PMC_PMBM_WRITE`. Inline helpers are `__bpcm_do_op`, `bpcm_rd`, and `bpcm_wr`.

## Control flow
`bpcm_wr` writes data then calls `__bpcm_do_op`; `bpcm_rd` calls `__bpcm_do_op` then reads `PMB_RD_DATA`. `__bpcm_do_op` writes a command, polls `PMB_CTRL` for completion, checks slave-error and timeout bits, delays one microsecond per iteration, and returns `0`, `-EIO`, or `-ETIMEDOUT`.

## Dependencies
It includes IO accessors, types, delays, and error helpers. It requires an already mapped PMB master `void __iomem *`.

## Integration points
It integrates reset/SMP code with BCM63xx PMB hardware by providing low-level register transaction primitives.

## Risks
The polling timeout and register offsets are hardware-specific. `bpcm_rd` reads `PMB_RD_DATA` even if the operation failed, so callers must honor the return value before trusting `*val`.

## Test/build signals
Signals include BCM63xx builds, static analysis of IO pointer use, PMB read/write smoke tests, timeout/error-path tests, and reset flows that depend on PMB transactions.
