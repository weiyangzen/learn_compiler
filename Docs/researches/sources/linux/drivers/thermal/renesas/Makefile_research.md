# Research: sources/linux/drivers/thermal/renesas/Makefile

## Purpose
Maps Renesas thermal Kconfig symbols to the object files compiled into the thermal subsystem.

## Important APIs/data structures
- `obj-$(CONFIG_RCAR_GEN3_THERMAL) += rcar_gen3_thermal.o`
- `obj-$(CONFIG_RCAR_THERMAL) += rcar_thermal.o`
- `obj-$(CONFIG_RZG2L_THERMAL) += rzg2l_thermal.o`
- `obj-$(CONFIG_RZG3E_THERMAL) += rzg3e_thermal.o`
- `obj-$(CONFIG_RZG3S_THERMAL) += rzg3s_thermal.o`

## Control flow
- Kbuild evaluates each `CONFIG_*` symbol as built-in, module, or disabled and includes the matching object accordingly.
- Each object is a standalone platform driver source file in the same directory.

## Dependencies
- Depends on Kconfig entries in `renesas/Kconfig`.
- The object files depend on thermal framework, OF/platform, and per-driver subsystem dependencies such as reset, runtime PM, IIO, syscon, or SMCCC.

## Integration points
- Integrates Renesas thermal drivers into the kernel thermal driver build.
- Keeps driver granularity one object per supported hardware family.

## Risks
- A Kconfig/object mismatch would make selected drivers fail to build or silently omit support.
- Renaming source files requires a matching Makefile update.

## Test/build signals
- Enabling each `CONFIG_*` should produce the corresponding `.o`.
- Module builds should produce independently loadable thermal platform driver modules where the Kconfig symbol is `m`.
