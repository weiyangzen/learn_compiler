# Research: sources/linux/arch/arm/include/asm/Kbuild

## Purpose
Declares which ARM architecture headers are generic passthroughs and which are generated artifacts in the `asm` include tree.

## Important APIs/data structures
- `generic-y += early_ioremap.h extable.h flat.h parport.h ring_buffer.h`
- `generated-y += mach-types.h unistd-nr.h`

## Control flow
During header export/build generation, Kbuild uses these lists to source some headers from generic implementations and to expect generated outputs for others.

## Dependencies
Depends on the surrounding Linux header-generation machinery rather than runtime code. It names only headers, not object files.

## Integration points
This file influences how the ARM `asm/` include tree is materialized for in-tree consumers and exported headers. The generated headers listed here are often consumed by wider architecture code.

## Risks
Incorrect classification would break header generation or export. Since this is declarative build metadata, regressions are build-time rather than runtime.

## Test/build signals
The signal is successful header generation/export during Kbuild. There is no runtime behavior.
