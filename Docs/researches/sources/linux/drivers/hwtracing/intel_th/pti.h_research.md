# Research: sources/linux/drivers/hwtracing/intel_th/pti.h

## Purpose
`pti.h` defines PTI/LPP control-register offsets and bit fields used by the Intel TH PTI output driver.

## Important APIs/data structures
- `REG_PTI_CTL` names the PTI control register offset within the PTI/GTH register window.
- Bit and mask macros describe enable, free-running clock, PTI width mode, LPP presence, clock divider, pattern generator, LPP destination, BSSB active, and busy status fields.
- `LPP_DEST_PTI` and `LPP_DEST_EXI` define software masks for valid LPP destinations.

## Control flow
No runtime code lives here. `pti.c` reads these fields in `read_hw_config()` and writes them in activation.

## Dependencies
It depends on kernel `BIT()` and bit-mask usage through including code. The values must match Intel TH PTI/LPP register layout.

## Integration points
`pti.c` includes this header for all PTI/LPP MMIO operations. GTH and core code do not directly include it; they interact through output callbacks.

## Risks
The include guard name says `__INTEL_TH_STH_H__`, which collides conceptually with `sth.h` despite different file content. Register-field mistakes affect physical PTI output configuration and LPP destination selection.

## Test/build signals
Successful build of `pti.c` validates the definitions. Runtime tests should compare sysfs mode/divider values against observed `REG_PTI_CTL` fields and verify LPP destination masks match present hardware bits.
