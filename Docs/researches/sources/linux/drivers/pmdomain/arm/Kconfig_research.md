# Research: sources/linux/drivers/pmdomain/arm/Kconfig

## Purpose
This Kconfig file exposes ARM firmware-backed PM-domain providers for SCMI performance domains, SCMI power domains, and SCPI power domains.

## Important APIs/Data Structures
It defines tristate symbols `ARM_SCMI_PERF_DOMAIN`, `ARM_SCMI_POWER_DOMAIN`, and `ARM_SCPI_POWER_DOMAIN`. SCMI options depend on `ARM_SCMI_PROTOCOL` or compile-test with OF; SCPI depends on `ARM_SCPI_PROTOCOL` or compile-test with OF. Each selects `PM_GENERIC_DOMAINS` when PM is enabled.

## Control Flow
Defaults follow the corresponding firmware protocol symbols. If built as modules, the help text names `scmi_perf_domain`, `scmi_pm_domain`, and `scpi_pm_domain`.

## Dependencies
These providers depend on their firmware protocol stacks and OF descriptions for domain providers.

## Integration Points
The ARM PM-domain Makefile maps the symbols to the corresponding C objects.

## Risks
Firmware-backed domains may be needed early in boot; modular builds can be too late for rootfs-critical devices as the help text warns for SCMI power domains. Missing PM_GENERIC_DOMAINS selection would break provider operation.

## Test/Build Signals
Build built-in and modular variants with SCMI and SCPI protocol support, plus compile-test combinations. Verify options default correctly with protocol symbols.
