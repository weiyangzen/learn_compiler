# Research: sources/linux/drivers/pmdomain/actions/Makefile

## Purpose
This Makefile selects Actions Semi Owl SPS PM-domain objects from Kconfig symbols.

## Important APIs/Data Structures
`obj-$(CONFIG_OWL_PM_DOMAINS_HELPER)` builds `owl-sps-helper.o`; `obj-$(CONFIG_OWL_PM_DOMAINS)` builds `owl-sps.o`.

## Control Flow
Kbuild evaluates the two object lines after Kconfig resolution. Enabling the provider selects the helper, so both objects are normally built together.

## Dependencies
The provider object depends on symbols exported by the helper object and on generic PM-domain APIs selected by Kconfig.

## Integration Points
This connects `drivers/pmdomain/actions/Kconfig` to the C sources in the same directory.

## Risks
If `owl-sps.o` builds without the helper, `owl_sps_set_pg` linkage fails. If the helper is built alone, it is harmless but only useful to consumers of the exported helper.

## Test/Build Signals
Build with `CONFIG_OWL_PM_DOMAINS=y`, `m` if allowed by future Kconfig changes, and disabled. Link should include helper before any unresolved references appear.
