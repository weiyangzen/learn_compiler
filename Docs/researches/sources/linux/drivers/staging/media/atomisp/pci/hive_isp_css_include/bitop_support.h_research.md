# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/bitop_support.h

## Purpose
This support header provides tiny bit set/get/clear macros used by CSS register and state manipulation code.

## Important APIs/data structures
macros/register constants `__BITOP_SUPPORT_H_INCLUDED__`, `bitop_setbit`, `bitop_getbit`, `bitop_clearbit`

## Control flow
There is no standalone runtime path; including this header selects declarations or inline definitions that are executed by the corresponding block implementation.

## Dependencies
the surrounding AtomISP CSS include tree and hardware register definitions.

## Integration points
Part of the AtomISP staging driver CSS hardware-abstraction layer for the ISP core block.

## Risks
Because this file controls include-time interface shape, mismatched inline/extern storage-class defines can produce duplicate definitions, missing symbols, or inconsistent host/firmware builds.

## Test/build signals
Build signal is successful macro expansion in users. Runtime signal is correct read-modify-write behavior for bitfields that use these macros.
