# Research: sources/linux/arch/arm/mach-omap2/clockdomains3xxx_data.c

## Purpose
Defines OMAP3xxx and AM35x clockdomain topology, wake/sleep dependency tables, autodependency policy, and init-time registration logic keyed by SoC revision.

## Important APIs/data structures
- Multiple wake/sleep dependency arrays for `gfx/sgx`, `per`, `usbhost`, `mpu`, `iva2`, `cam`, `dss`, and `neon` domains.
- Static `struct clockdomain` objects for OMAP3430, OMAP3430 ES1/ES2+, and AM35x variants.
- Autodependency tables `clkdm_autodeps[]` and `clkdm_am35x_autodeps[]`.
- Registration lists `clockdomains_common[]`, `clockdomains_omap3430[]`, `clockdomains_omap3430es1[]`, `clockdomains_omap3430es2plus[]`, and `clockdomains_am35x[]`.
- `omap3xxx_clockdomains_init()`.

## Control flow
Initialization exits unless `cpu_is_omap34xx()`. It registers OMAP3 ops and common domains, then branches on `omap_rev()`: AM35x revisions register AM35x-specific domains and autodeps; other 34xx revisions register the base 3430 set plus either ES1 or ES2+ supplemental domains, then install the matching autodep table. Finally it completes framework initialization.

## Dependencies
Depends on the generic clockdomain framework, PRM/CM 34xx register bits, shared common clockdomain data, and SoC revision detection.

## Integration points
Provides the major OMAP3 clockdomain model used by the clockdomain core. Its autodeps are explicitly consumed by `clockdomain.c` during clock enable/disable handling.

## Risks
The file mixes multiple silicon generations and an AM35x derivative in one table set, making revision checks critical. Comments note incomplete hardware-dependency modeling and dep-bit sharing caveats. Autodeps are described as deprecated but still necessary, which is a maintenance burden.

## Test/build signals
Runtime correctness depends on selecting the right revision-specific table and autodep set. Build linkage checks shared symbols and OMAP3 ops availability. Low-power regressions on OMAP3 often trace back to data-table mistakes here.
