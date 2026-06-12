# Research: sources/linux/drivers/thermal/renesas/Kconfig

## Purpose
Defines the build-time configuration entries for Renesas thermal drivers. It exposes separate tristate options for legacy R-Car, R-Car Gen3/Gen4 and RZ/G2, RZ/G2L, RZ/G3E, and RZ/G3S thermal sensor drivers.

## Important APIs/data structures
- `CONFIG_RCAR_THERMAL` enables the legacy R-Car thermal driver.
- `CONFIG_RCAR_GEN3_THERMAL` enables R-Car Gen3/Gen4 and RZ/G2 THS support.
- `CONFIG_RZG2L_THERMAL` enables the RZ/G2L TSU driver.
- `CONFIG_RZG3E_THERMAL` enables the RZ/G3E TSU driver.
- `CONFIG_RZG3S_THERMAL` enables the RZ/G3S TSU driver.

## Control flow
- Kconfig evaluation selects whether the corresponding object entries in `renesas/Makefile` are compiled.
- Most options are gated by `ARCH_RENESAS || COMPILE_TEST`; RZ/G3S is gated by `ARCH_R9A08G045 || COMPILE_TEST`.
- RZ/G3S additionally requires `OF`, `IIO`, and `RZG2L_ADC` because the driver reads temperature through an IIO ADC channel.

## Dependencies
- Architecture gates: `ARCH_RENESAS`, `ARCH_R9A08G045`, or `COMPILE_TEST`.
- Common driver needs include `HAS_IOMEM` and `OF` for the older R-Car and RZ/G2L/Gen3 entries.
- RZ/G3S depends on the IIO subsystem and the RZ/G2L ADC driver.

## Integration points
- Feeds `drivers/thermal/renesas/Makefile`.
- Provides menu entries under the broader thermal subsystem Kconfig hierarchy.
- Controls whether platform drivers with Renesas-compatible OF match tables are available.

## Risks
- Missing dependency declarations can expose drivers to compile-test configurations without required headers or subsystem symbols.
- RZ/G3E has fewer explicit dependencies than nearby drivers, relying on selected/global dependencies for MMIO, OF, reset, clock, syscon, and SMCCC APIs.
- Selecting the wrong Renesas option for a board leaves matching DT nodes without a thermal driver.

## Test/build signals
- `CONFIG_*` values should produce exactly the object files listed in the adjacent Makefile.
- `COMPILE_TEST` builds are useful for dependency validation.
- Runtime proof is driver probe on matching Renesas thermal DT compatibles.
