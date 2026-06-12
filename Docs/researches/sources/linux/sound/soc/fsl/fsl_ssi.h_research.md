# Research: sources/linux/sound/soc/fsl/fsl_ssi.h

## Purpose

This header defines SSI register offsets, bit-field macros, AC97 control bits, FIFO helper macros, and the optional debugfs statistics interface shared by `fsl_ssi.c` and `fsl_ssi_dbg.c`.

## Important APIs/Data Structures

- Register offset macros cover TX/RX data registers, SCR/SISR/SIER, TX/RX config, TX/RX clock control, FIFO control/status, test/option registers, AC97 registers, slot masks, and AC97 channel status/enable/disable registers.
- Direction helpers such as `REG_SSI_SxCR(tx)`, `REG_SSI_SxCCR(tx)`, and `REG_SSI_SxMSK(tx)` abstract TX/RX register selection.
- SCR, SISR, SIER, STCR, SRCR, SxCCR, SFCSR, STR, SOR, and SACNT field masks encode SSI control, status, interrupts, clocking, FIFO, test, option, and AC97 behavior.
- `struct fsl_ssi_dbg` stores a debugfs dentry and interrupt counter fields when `CONFIG_DEBUG_FS` is enabled.
- `fsl_ssi_dbg_isr`, `fsl_ssi_debugfs_create`, and `fsl_ssi_debugfs_remove` are declared when debugfs is enabled and replaced with no-op inline stubs otherwise.

## Control Flow

The header itself has no executable flow. `fsl_ssi.c` uses the register macros to configure clocks, formats, FIFO watermarks, AC97 transactions, DMA interrupts, and suspend/resume state. `fsl_ssi_dbg.c` uses SISR/SIER bit definitions and `struct fsl_ssi_dbg` to count and display interrupt events.

## Dependencies

The header forward-declares `struct device` and relies on kernel types such as `u32`, `struct dentry`, and bit-level constants through the including compilation units. Debugfs-specific declarations are gated by `IS_ENABLED(CONFIG_DEBUG_FS)`.

## Integration Points

The macros form the ABI between the SSI C driver and the hardware. Debugfs integration is optional and transparent to the main driver because the no-op stubs preserve buildability when debugfs is disabled. AC97 constants are consumed by the AC97 bus ops and stream setup in `fsl_ssi.c`.

## Risks

Many macros directly encode hardware write-clear, volatile, or precious registers. Misclassifying these in regmap callbacks can lose FIFO or AC97 data. Word-length and divider macros assume valid caller input, so validation must remain in C code. The debug struct layout only exists with debugfs enabled; code must keep using the declared helper functions rather than touching fields under disabled debugfs builds.

## Test/Build Signals

Build signals include successful compilation with both `CONFIG_DEBUG_FS=y` and disabled debugfs, AC97 enabled/disabled combinations, and target CPU endianness format paths. Runtime issues traceable to this header would show as wrong SSI clock/frame format, FIFO watermark errors, AC97 register access failures, or missing/incorrect debugfs interrupt counters.
