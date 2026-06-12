# Research: sources/linux/drivers/media/i2c/ccs/ccs-regs.h

## Purpose

`ccs-regs.h` is the generated register-definition contract for the CCS driver. It defines CCS register addresses, register widths, private conversion flags, bit masks, shifts, enum-like values, indexed register helpers, and min/max index constants used throughout the driver.

## Important APIs/Data Structures

- Register macros use `CCI_REG8`, `CCI_REG16`, and `CCI_REG32` to encode address and width.
- Private flags `CCS_FL_FLOAT_IREAL` and `CCS_FL_IREAL` mark registers whose values require conversion by `ccs_reg_conv()`.
- `CCS_BUILD_BUG` validates that private flags fit in the CCI private mask.
- `CCS_R_*` macros cover identity, frame/data format, mode control, timing, PLL, crop/output, scaling, compression, test patterns, PHY, data transfer, correction features, flash, PDAF, bracketing, and capability limit registers.
- Companion masks/shifts/value macros encode bitfield semantics such as Bayer order, frame format pixel codes, CSI signalling mode, compression mode, test pattern modes, PHY capabilities, and feature capabilities.
- Indexed helpers such as `CCS_R_FRAME_FORMAT_DESCRIPTOR(n)`, `CCS_R_DATA_TRANSFER_IF_1_DATA(p)`, and `CCS_R_BINNING_SUB_TYPE(n)` define register ranges.

## Control Flow

This header has no executable flow. Runtime code uses these macros to construct register reads/writes and to interpret bitfields. `ccs-reg-access.c` checks conversion flags, and `ccs-core.c` uses masks/shifts to configure and validate sensor features.

## Dependencies

- Includes Linux `bits.h`.
- Includes media `v4l2-cci.h` for CCI register-width encodings and private flag masks.
- Generated in sync with `ccs-limits.c` and `ccs-limits.h`.

## Integration Points

- `ccs-core.c` uses these macros for all standard sensor register operations, limit interpretation, data-format selection, streaming, PLL, controls, NVM, and media frame descriptors.
- `ccs-limits.c` maps logical limits to register macros from this header.
- `ccs-reg-access.c` relies on width and conversion bits embedded in each register macro.
- Static-data read lookup strips register macros down to 16-bit addresses through `CCS_REG_ADDR()`.

## Risks

- The file is generated and marked do-not-modify; manual edits can desynchronize the register map from generated limits and the CCS specification.
- Register-width encoding is part of each macro; wrong width can corrupt reads/writes and limit-buffer layout.
- Private conversion flags share the CCI register encoding space and depend on `CCS_BUILD_BUG` staying valid.
- Indexed register macros and min/max constants must remain consistent with generated limit sizes and parser consumers.

## Test/Build Signals

- Build signal is successful compilation with `CCS_BUILD_BUG` and all call sites resolving their `CCS_R_*` macros.
- Runtime signal is correct sensor identification, limit reads, mode programming, PLL programming, and data-transfer register access.
- Regression coverage should include bitfield interpretation for format descriptors, data-format descriptors, CSI signalling, clock capability conversion, and binning/scaling capability fields.
