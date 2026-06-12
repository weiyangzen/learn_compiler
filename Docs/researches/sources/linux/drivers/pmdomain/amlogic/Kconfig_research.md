# Research: sources/linux/drivers/pmdomain/amlogic/Kconfig

## Purpose
This Kconfig file exposes Amlogic Meson PM-domain provider options.

## Important APIs/Data Structures
It defines `MESON_EE_PM_DOMAINS` for Everything-Else register-based domains and `MESON_SECURE_PM_DOMAINS` for secure-monitor controlled domains.

## Control Flow
Both symbols are tristate, default to `ARCH_MESON`, depend on PM and OF support, and select generic PM-domain and OF provider support. The secure provider additionally depends on `MESON_SM` and `HAVE_ARM_SMCCC`.

## Dependencies
The EE driver depends on Amlogic architecture or compile-test coverage. The secure driver requires the Meson secure-monitor firmware interface and ARM SMCCC support.

## Integration Points
The Amlogic Makefile maps these symbols to `meson-ee-pwrc.o` and `meson-secure-pwrc.o`.

## Risks
Wrong dependencies can expose drivers without required firmware/regmap APIs or hide them from valid Meson builds. Defaults affect platform defconfigs and boot availability for built-in consumers.

## Test/Build Signals
Kconfig/build tests should cover built-in and module variants, `ARCH_MESON`, `COMPILE_TEST`, and secure-monitor disabled configurations.
