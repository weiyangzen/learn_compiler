# Research: sources/linux/arch/arm/mach-omap2/powerdomains2xxx_3xxx_data.c

## Purpose
Defines two shared powerdomain descriptors reused across OMAP2 and OMAP3 families: the GFX powerdomain and the always-on wakeup powerdomain.

## Important APIs/Data Structures
- `struct powerdomain gfx_omap2_pwrdm`
- `struct powerdomain wkup_omap2_pwrdm`
- Both objects are exported for use by family-specific powerdomain registration files.

## Control Flow
- Pure data file with no init function.
- Family-specific files include these objects in their registration arrays.

## Dependencies
- Depends on `powerdomain.h`, PRCM common headers, and `prm.h` for module offsets.

## Integration Points
- Shared by `powerdomains2xxx_data.c` and `powerdomains3xxx_data.c`.
- Keeps common OMAP2/3 powerdomain definitions in one place.

## Risks
- Because the same objects are reused across multiple SoCs, assumptions that are only mostly shared can become latent bugs.
- The comment notes that some hardware variants lack GFX even though the object exists, so selection logic in consumers must stay correct.

## Test/Build Signals
- Build signal is successful linkage of OMAP2/3 powerdomain data files.
- Runtime signal is correct inclusion or exclusion of these domains by the SoC-specific init path.
