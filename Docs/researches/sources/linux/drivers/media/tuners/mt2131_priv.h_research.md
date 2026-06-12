# Research: sources/linux/drivers/media/tuners/mt2131_priv.h

## Purpose
`mt2131_priv.h` defines private MT2131 register aliases, fixed IF/reference constants, and the private state structure used by `mt2131.c`.

## Important APIs and Data Structures
- Register aliases include `MT2131_PWR`, `MT2131_UPC_1`, `MT2131_AGC_RL`, and `MT2131_MISC_2`.
- Frequency constants are in kHz: `MT2131_IF1` is 1220 MHz, `MT2131_IF2` is 44 MHz, and `MT2131_FREF` is 16 MHz.
- `struct mt2131_priv` stores the public config pointer, I2C adapter pointer, and cached actual frequency.

## Control Flow
The header has no functions. Its constants are consumed by PLL calculations, initialization writes, and cached state handling in `mt2131.c`.

## Dependencies
It depends on `struct mt2131_config` from the public header and on kernel I2C/frontend types included by the C file.

## Integration Points
This header is private to the MT2131 implementation. It connects the public config to low-level I2C programming and cached frontend query results.

## Risks
The constants hard-code IF and reference assumptions, which makes public attach parameters such as `if1` ineffective unless the implementation is changed. Register aliases are only partial; code also uses literal register numbers, so maintenance can drift between named and unnamed registers.

## Test and Build Signals
Build coverage is through `mt2131.c`. Runtime validation is indirect through successful init sequences, PLL tuning, and frequency/status queries.
