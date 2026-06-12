# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_timer_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS GP timer block.

## Important APIs/data structures
macros/register constants `__GP_TIMER_LOCAL_H_INCLUDED__`, `_REG_GP_TIMER_RESET_REG`, `_REG_GP_TIMER_OVERALL_ENABLE`, `_REG_GP_TIMER_ENABLE_ID`, `_REG_GP_TIMER_VALUE_ID`, `_REG_GP_TIMER_COUNT_TYPE_ID`, `_REG_GP_TIMER_SIGNAL_SELECT_ID`, `_REG_GP_TIMER_IRQ_TRIGGER_VALUE_ID`, `_REG_GP_TIMER_IRQ_TIMER_SELECT_ID`, `_REG_GP_TIMER_IRQ_ENABLE_ID`

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"gp_timer_global.h"`, `"gp_timer_defs.h"`, `"hive_isp_css_defs.h"`; SP control/DMEM definitions.

## Integration points
Called through the `gp_timer_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
