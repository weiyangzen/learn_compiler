# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS GP device block.

## Important APIs/data structures
types `gp_device_state_s`; macros/register constants `__GP_DEVICE_LOCAL_H_INCLUDED__`, `_REG_GP_SDRAM_WAKEUP_ADDR`, `_REG_GP_IDLE_ADDR`, `_REG_GP_SP_STREAM_STAT_ADDR`, `_REG_GP_SP_STREAM_STAT_B_ADDR`, `_REG_GP_ISP_STREAM_STAT_ADDR`, `_REG_GP_MOD_STREAM_STAT_ADDR`, `_REG_GP_SP_STREAM_STAT_IRQ_COND_ADDR`, `_REG_GP_SP_STREAM_STAT_B_IRQ_COND_ADDR`, `_REG_GP_ISP_STREAM_STAT_IRQ_COND_ADDR`, and 60 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"gp_device_global.h"`; GP-device register access; SP control/DMEM definitions.

## Integration points
Called through the `gp_device_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
