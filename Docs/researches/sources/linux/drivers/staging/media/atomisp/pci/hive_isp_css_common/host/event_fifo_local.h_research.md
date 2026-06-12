# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_local.h

## Purpose
This local header defines the host-visible state, register offsets, masks, or type aliases needed to inspect and control the AtomISP CSS event FIFO block.

## Important APIs/data structures
types `event_ID_t`; macros/register constants `_EVENT_FIFO_LOCAL_H`, `EVENT_QUERY_BIT`

## Control flow
There is no executable runtime flow in this header. Its control effect is compile-time: included code uses the constants and types to compute register offsets, pack command words, size arrays, and interpret hardware state.

## Dependencies
includes `"event_fifo_global.h"`.

## Integration points
Called through the `event_fifo_local` public interface included by higher-level AtomISP CSS code. Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The main risk is hardware ABI drift: these constants are not self-validating, and a wrong offset, bit width, or array size can silently program the wrong register or desynchronize host code from firmware.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
