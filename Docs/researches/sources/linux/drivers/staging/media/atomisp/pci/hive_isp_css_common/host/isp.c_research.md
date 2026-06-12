# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/isp.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS ISP core block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `cnd_isp_irq_enable`, `isp_is_ready`, `isp_is_sleeping`, `isp_start`, `isp_wake`

## Control flow
The functions manipulate ISP control bits: conditional IRQ enable clears or sets the IRQ-ready bit, readiness/sleeping queries read status bits, and start/wake set start/run-related bits with a short delay after start.

## Dependencies
includes `<linux/delay.h>`, `<system_global.h>`, `"isp.h"`, `"isp_private.h"`, `"assert_support.h"`; `assert_support.h` validation; SP control/DMEM definitions.

## Integration points
Called through the `isp` public interface included by higher-level AtomISP CSS code. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
These helpers expose raw lifecycle control. Callers must order firmware loading, cache setup, and start/wake correctly because the file does not validate broader ISP state.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
