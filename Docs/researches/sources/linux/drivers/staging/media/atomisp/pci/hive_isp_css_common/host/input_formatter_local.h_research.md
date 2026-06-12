# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS input formatter block.

## Important APIs/data structures
types `input_formatter_switch_state_t`, `input_formatter_state_t`, `input_formatter_bin_state_t`, `input_formatter_switch_state_s`, `input_formatter_state_s`, `input_formatter_bin_state_s`; macros/register constants `__INPUT_FORMATTER_LOCAL_H_INCLUDED__`, `HIVE_IF_FSM_SYNC_STATUS`, `HIVE_IF_FSM_SYNC_COUNTER`, `HIVE_IF_FSM_DEINTERLEAVING_IDX`, `HIVE_IF_FSM_DECIMATION_H_COUNTER`, `HIVE_IF_FSM_DECIMATION_V_COUNTER`, `HIVE_IF_FSM_DECIMATION_BLOCK_V_COUNTER`, `HIVE_IF_FSM_PADDING_STATUS`, `HIVE_IF_FSM_PADDING_ELEMENT_COUNTER`, `HIVE_IF_FSM_VECTOR_SUPPORT_ERROR`, and 3 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"input_formatter_global.h"`, `"isp.h"`; SP control/DMEM definitions.

## Integration points
Called through the `input_formatter_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
