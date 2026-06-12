# Research: sources/linux/drivers/media/i2c/ths8200_regs.h

## Purpose

`ths8200_regs.h` defines register offsets for the TI THS8200 video encoder. It is the hardware register map consumed by `ths8200.c` for chip control, color-space conversion, data path setup, display timing generator programming, DAC control, and miscellaneous output configuration.

## Important APIs and Data Structures

- `THS8200_VERSION` and `THS8200_CHIP_CTL` provide chip identification and core power/reset/test control offsets.
- `THS8200_CSC_*` and `THS8200_CSM_*` constants cover color-space conversion and color-space matrix/shifter registers.
- `THS8200_DATA_CNTL` controls input data path format.
- `THS8200_DTG1_*` constants cover the first display timing generator block, including sync amplitudes, blanking specifications, total pixels, frame and field size, and mode.
- `THS8200_DTG2_*` constants cover breakpoint line types, transmitted sync lengths, delays, live pixel/line counters, and DTG2 control.
- DAC, CGMS, and miscellaneous LPF/PPL constants are defined for output support.

## Control Flow

The header has no executable control flow. In `ths8200.c`, constants from this header are used by initialization, stream/power control, status logging, and DV timing setup. The driver writes timing-derived values into DTG1 and DTG2 registers using these offsets.

## Dependencies

The header is standalone apart from C preprocessing and its include guard. It is included by `ths8200.c` and assumes the consumer uses byte-wide register addresses.

## Integration Points

The direct integration point is the THS8200 driver. `ths8200_setup()` uses the timing generator constants heavily, `ths8200_core_init()` uses chip/data/DTG1 constants, and `ths8200_log_status()` reads version, chip control, and DTG2 counters.

## Risks

- The header defines `THS8200_CSM_MULT_RCR_LSB` twice with the same value; harmless for compilation but a maintenance smell.
- It provides offsets only, not masks or field helpers, so the driver embeds bit shifts and masks directly.
- A wrong offset here would silently misprogram hardware because most writes are not semantically validated.

## Test and Build Signals

Build validation is successful inclusion by `ths8200.c`. Runtime validation is indirect: chip version reads from `THS8200_VERSION`, stream/power changes through `THS8200_CHIP_CTL`, and correct video timing output after programming DTG registers.
