# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/fifo_monitor_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS FIFO monitor block.

## Important APIs/data structures
types `fifo_switch_t`, `fifo_channel_t`, `fifo_switch`, `fifo_channel`, `fifo_channel_state_s`, `fifo_switch_state_s`, `fifo_monitor_state_s`; macros/register constants `__FIFO_MONITOR_LOCAL_H_INCLUDED__`, `_hive_str_mon_valid_offset`, `_hive_str_mon_accept_offset`, `FIFO_CHANNEL_SP_VALID_MASK`, `FIFO_CHANNEL_SP_VALID_B_MASK`, `FIFO_CHANNEL_ISP_VALID_MASK`, `FIFO_CHANNEL_MOD_VALID_MASK`

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `<type_support.h>`, `"fifo_monitor_global.h"`, `"hive_isp_css_defs.h"`; SP control/DMEM definitions.

## Integration points
Called through the `fifo_monitor_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
