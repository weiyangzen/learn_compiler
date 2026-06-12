# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/csi_rx.h

## Purpose
This umbrella include assembles the CSI receiver public/private interface by including system-local definitions, CSI RX local definitions, and the public/private declarations.

## Important APIs/data structures
macros/register constants `__CSI_RX_H_INCLUDED__`

## Control flow
There is no standalone runtime path; including this header selects declarations or inline definitions that are executed by the corresponding block implementation.

## Dependencies
includes `"system_local.h"`, `"csi_rx_local.h"`, `"csi_rx_public.h"`, `"csi_rx_private.h"`.

## Integration points
Integrates with CSI receiver, GP device input selector/switch, and input-system network programming.

## Risks
Because this file controls include-time interface shape, mismatched inline/extern storage-class defines can produce duplicate definitions, missing symbols, or inconsistent host/firmware builds.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
