# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS IRQ controller block.

## Important APIs/data structures
types `virq_id`, `virq_info`; macros/register constants `__IRQ_LOCAL_H_INCLUDED__`, `HIVE_GP_DEV_IRQ_NUM_IRQS`, `HIVE_IFMT_IRQ_NUM_IRQS`, `IRQ_ID_OFFSET`, `IRQ0_ID_OFFSET`, `IRQ1_ID_OFFSET`, `IRQ2_ID_OFFSET`, `IRQ3_ID_OFFSET`, `IRQ_END_OFFSET`, `IRQ0_ID_N_CHANNEL`, and 3 more

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"irq_global.h"`, `<irq_controller_defs.h>`, `"hive_isp_css_defs.h"`, `"input_formatter_subsystem_defs.h"`, `"input_system_defs.h"`, `"input_selector_defs.h"`; SP control/DMEM definitions.

## Integration points
Called through the `irq_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
