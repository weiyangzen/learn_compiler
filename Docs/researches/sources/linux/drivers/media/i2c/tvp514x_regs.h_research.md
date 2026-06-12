# Research: sources/linux/drivers/media/i2c/tvp514x_regs.h

## Purpose

`tvp514x_regs.h` defines the register map, chip IDs, standard-selection bits, status bits, token constants, and tokenized register-entry structure used by the TVP5146/TVP5147 decoder driver. It is the hardware vocabulary for `tvp514x.c`.

## Important APIs and Data Structures

- `REG_*` macros enumerate decoder registers from input selection and video standard through VDP, FIFO, interrupt, chip ID, and VBUS access registers.
- `TVP514X_CHIP_ID_MSB`, `TVP5146_CHIP_ID_LSB`, and `TVP5147_CHIP_ID_LSB` define expected identification values.
- `VIDEO_STD_*` constants define the low-bit encoding for auto, NTSC, PAL, SECAM, and related standards.
- `STATUS_*` bit masks identify lock and signal status bits read from `REG_STATUS1`.
- `TOK_WRITE`, `TOK_TERM`, `TOK_DELAY`, and `TOK_SKIP` describe tokenized register-list operations.
- `struct tvp514x_reg` stores one token, register offset, and value or delay.

## Control Flow

The header has no executable control flow. `tvp514x.c` uses `struct tvp514x_reg` arrays to describe default and chip-specific initialization sequences. `tvp514x_write_regs()` interprets token values by writing registers, skipping entries, delaying, or terminating the sequence.

## Dependencies

The header is standalone and uses only basic integer types made available by the including kernel source. It is included by `tvp514x.c`.

## Integration Points

The TVP514x driver consumes nearly every functional group: detection reads chip ID registers, standard selection writes `REG_VIDEO_STD`, query checks status and standard status registers, controls write brightness/contrast/saturation/hue/autogain registers, routing writes input and output formatter registers, and stream initialization uses VBUS and operation mode registers.

## Risks

- The header defines register offsets and bit masks only; most field composition remains in `tvp514x.c`.
- A typo exists in macro names `REG_FAST_SWTICH_CONTROL` and `REG_FAST_SWTICH_SCART_DELAY`; callers must use the misspelled names.
- Hardware supports more standard encodings than the driver currently exposes, so constants can imply broader capability than the implementation provides.
- Incorrect token use in register arrays can skip required writes or delay unexpectedly.

## Test and Build Signals

Build validation is successful inclusion by `tvp514x.c`. Runtime validation is indirect: chip detection should match ID constants, stream init lists should execute through token interpretation, lock bits should be interpreted correctly during standard query, and control writes should reach the intended register offsets.
