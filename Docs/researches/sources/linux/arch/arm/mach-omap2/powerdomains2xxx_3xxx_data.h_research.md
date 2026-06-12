# Research: sources/linux/arch/arm/mach-omap2/powerdomains2xxx_3xxx_data.h

## Purpose
Declares the shared OMAP2/3 powerdomain descriptors defined in `powerdomains2xxx_3xxx_data.c`.

## Important APIs/Data Structures
- `extern struct powerdomain gfx_omap2_pwrdm`
- `extern struct powerdomain wkup_omap2_pwrdm`

## Control Flow
- Header-only declaration file with no runtime behavior.

## Dependencies
- Includes `powerdomain.h` for the `struct powerdomain` definition.

## Integration Points
- Included by OMAP2 and OMAP3 family powerdomain data sources.

## Risks
- Limited risk beyond declaration drift between header and implementation.

## Test/Build Signals
- Build signal is successful compilation of all consumers with matching definitions.
