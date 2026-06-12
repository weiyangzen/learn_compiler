# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gdc.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS GDC block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `gdc_lut_store`, `gdc_lut_convert_to_isp_format`, `gdc_get_unity`, `gdc_reg_store`

## Control flow
Control flow is intentionally shallow: public functions assert the block ID or arguments, compute the relevant register address or packed command, and delegate the actual MMIO or memory transfer to private helpers such as `*_reg_store()`, `*_reg_load()`, or subsystem-specific accessors.

## Dependencies
includes `"gdc_device.h"`, `"device_access.h"`, `"assert_support.h"`, `"gdc_private.h"`; CSS device MMIO access helpers; `assert_support.h` validation; SP control/DMEM definitions.

## Integration points
Called through the `gdc` public interface included by higher-level AtomISP CSS code.

## Risks
Most validation is via assertions and raw hardware state is manipulated directly. Callers must provide correct sequencing and serialization around reset, IRQ, memory, or command operations.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
