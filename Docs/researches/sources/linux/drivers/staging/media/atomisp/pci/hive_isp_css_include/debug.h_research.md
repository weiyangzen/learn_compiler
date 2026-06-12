# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/debug.h

## Purpose
This umbrella include assembles the debug-buffer interface and controls whether public and private debug helpers are emitted as extern declarations or static inline definitions.

## Important APIs/data structures
macros/register constants `__DEBUG_H_INCLUDED__`, `STORAGE_CLASS_DEBUG_H`, `STORAGE_CLASS_DEBUG_C`

## Control flow
There is no standalone runtime path; including this header selects declarations or inline definitions that are executed by the corresponding block implementation.

## Dependencies
includes `"system_local.h"`, `"debug_local.h"`, `"debug_public.h"`, `"debug_private.h"`.

## Integration points
Part of the AtomISP staging driver CSS hardware-abstraction layer for the debug buffer block.

## Risks
Because this file controls include-time interface shape, mismatched inline/extern storage-class defines can produce duplicate definitions, missing symbols, or inconsistent host/firmware builds.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
