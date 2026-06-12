# Research: sources/linux/sound/soc/spear/spdif_in_regs.h

## Purpose
This header defines SPEAr SPDIF input register offsets and bit masks.

## Important APIs/Data Structures
Register offsets include `SPDIF_IN_CTRL`, `SPDIF_IN_IRQ_MASK`, `SPDIF_IN_IRQ`, and `SPDIF_IN_STA`. Bit definitions cover parity/status/user/valid/block enables, sample size modes, validity/sample/enable bits, data swap/revert, 16-bit extraction, FIFO threshold, IRQ conditions, and lock status.

## Control Flow
No executable flow is present. `spdif_in.c` combines these constants to configure capture, select sample format, mask/unmask IRQs, and interpret IRQ status.

## Dependencies
It has no external dependencies beyond C preprocessor inclusion.

## Integration Points
This is included only by the SPEAr SPDIF input driver.

## Risks
Incorrect bit definitions directly affect hardware programming. The nested indentation style means definitions are still global macros and may collide if reused broadly.

## Test/Build Signals
Compile signal is successful inclusion by `spdif_in.c`. Runtime validation is correct capture enablement and accurate IRQ error reporting.
