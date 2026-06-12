# Research: sources/linux/drivers/firmware/psci/Kconfig

## Purpose
Defines PSCI firmware core and optional PSCI checker configuration.

## Important APIs/data structures
`ARM_PSCI_FW` is a bool for PSCI firmware support. `ARM_PSCI_CHECKER` enables startup checks for hotplug and suspend behavior.

## Control flow
Kconfig allows the checker only when PSCI firmware, CPU hotplug, and CPU idle are enabled and torture tests are disabled.

## Dependencies
Depends on CPU hotplug, CPU idle, and absence of `TORTURE_TEST` for checker mode.

## Integration points
Feeds the PSCI Makefile to build core PSCI and checker objects.

## Risks
Checker can interfere with stress/torture CPU hotplug tests, so Kconfig excludes that combination.

## Test/build signals
Build with `ARM_PSCI_FW`; enable checker in compatible configs to run startup validation.
