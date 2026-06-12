# Research: sources/linux/drivers/pmdomain/actions/Kconfig

## Purpose
This Kconfig file defines Actions Semi Owl Smart Power System PM-domain options.

## Important APIs/Data Structures
It gates options under `ARCH_ACTIONS || COMPILE_TEST`. `OWL_PM_DOMAINS_HELPER` is an internal bool helper symbol. `OWL_PM_DOMAINS` is the visible SPS power-domain provider option; it depends on `PM`, selects the helper and `PM_GENERIC_DOMAINS`, and documents S500/S700/S900 support.

## Control Flow
When the architecture or compile-test condition is true, users may enable `OWL_PM_DOMAINS`. Kconfig then selects the helper symbol so the shared `owl_sps_set_pg()` helper builds alongside the provider.

## Dependencies
The provider depends on generic PM support and the Actions architecture or compile-test coverage. Runtime use also requires matching device-tree nodes, but that is outside Kconfig.

## Integration Points
The corresponding Makefile maps `OWL_PM_DOMAINS_HELPER` to `owl-sps-helper.o` and `OWL_PM_DOMAINS` to `owl-sps.o`.

## Risks
The helper is selected automatically; making it user-visible or forgetting the select would break `owl-sps.o` linkage. Missing `PM_GENERIC_DOMAINS` selection would allow building a provider without its framework.

## Test/Build Signals
Kconfig tests should verify the option appears for `ARCH_ACTIONS` and `COMPILE_TEST`, disappears otherwise, and builds both helper and provider objects when enabled.
