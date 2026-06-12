# Research: sources/linux/sound/soc/mxs/mxs-saif.h

## Purpose
This header defines MXS SAIF register offsets, bit masks, the SAIF private state structure, and exported MCLK helper prototypes.

## Important APIs/data structures
Important definitions include `SAIF_CTRL`, `SAIF_STAT`, `SAIF_DATA`, reset/clock-gate/run bits, FIFO IRQ bits, word length fields, clock multiplier fields, and `MXS_SAIF_MCLK`. `struct mxs_saif` stores device/clock/MMIO pointers, MCLK state, instance/master IDs, current rate, ongoing flag, FIFO error counters, and stopped/running state.

## Control flow
The header has no executable flow, but the bitfield macros drive control flow in `mxs-saif.c` for reset, clock, format, and trigger operations.

## Dependencies
It includes `mxs-pcm.h` and expects kernel integer/device/clock types from including source files.

## Integration points
`mxs-saif.c` uses all register definitions and exports `mxs_saif_get_mclk()`/`mxs_saif_put_mclk()` declared here. `mxs-sgtl5000.c` includes this header to request SAIF MCLK.

## Risks
Register macros are raw numeric masks with no type safety. The `mxs_saif[2]` assumption in the implementation is mirrored by the structure fields but not enforced by this header.

## Test/build signals
Compile-time validation is successful inclusion from SAIF and machine drivers. Runtime signals are indirect: correct register programming, clock control, and MCLK helper behavior.
