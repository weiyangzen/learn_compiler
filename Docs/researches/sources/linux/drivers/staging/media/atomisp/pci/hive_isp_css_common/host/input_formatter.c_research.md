# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS input formatter block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `input_formatter_rst`, `input_formatter_get_alignment`, `input_formatter_set_fifo_blocking_mode`, `input_formatter_get_switch_state`, `input_formatter_get_state`, `input_formatter_bin_get_state`

## Control flow
Reset and mode helpers write the formatter soft-reset, FIFO blocking, and switch register arrays. State dump functions read the configured registers and FSM/status counters into `input_formatter_state_t`, `input_formatter_switch_state_t`, or `input_formatter_bin_state_t` for diagnostics.

## Dependencies
includes `"system_global.h"`, `"input_formatter.h"`, `<type_support.h>`, `"gp_device.h"`, `"assert_support.h"`, `"input_formatter_private.h"`; `assert_support.h` validation; GP-device register access; SP control/DMEM definitions.

## Integration points
Called through the `input_formatter` public interface included by higher-level AtomISP CSS code.

## Risks
Array indexes depend on `N_INPUT_FORMATTER_ID` and formatter-specific binary-copy capability; stale register maps would produce misleading dumps or writes to the wrong IF block.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
