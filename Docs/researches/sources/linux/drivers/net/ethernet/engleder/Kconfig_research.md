# Research: sources/linux/drivers/net/ethernet/engleder/Kconfig

## Purpose
- This Kconfig file defines the Engleder Ethernet vendor menu and the TSN endpoint driver configuration symbols.
- It lets users enable the Engleder TSN endpoint MAC driver and, optionally, its self-test support.

## Important APIs/Data Structures
- `NET_VENDOR_ENGLEDER` is a boolean vendor gate with default `y`.
- `TSNEP` is a tristate symbol named `TSN endpoint support`.
- `TSNEP_SELFTESTS` is a boolean symbol that enables optional self-test object inclusion.

## Control Flow
- If `NET_VENDOR_ENGLEDER` is disabled, the TSNEP-specific configuration questions are skipped.
- When `TSNEP` is set to built-in or module, Kbuild can compile the TSN endpoint driver.
- When `TSNEP_SELFTESTS` is enabled, the Makefile adds the self-test object to the TSNEP module or built-in driver.

## Dependencies
- `TSNEP` depends on `HAS_IOMEM`, `HAS_DMA`, and `PTP_1588_CLOCK_OPTIONAL`.
- `TSNEP` selects `PHYLIB` and `PAGE_POOL`, matching the driver's PHY and RX page-pool usage.
- `TSNEP_SELFTESTS` depends on `TSNEP`.

## Integration Points
- Feeds `CONFIG_TSNEP` and `CONFIG_TSNEP_SELFTESTS` into `drivers/net/ethernet/engleder/Makefile`.
- Provides the user-facing Kconfig help text for a module named `tsnep`.
- Sits under the wider Ethernet vendor configuration hierarchy.

## Risks
- Optional PTP dependency allows builds without a PTP clock provider, so driver code must keep PTP paths conditional or tolerant of absent clock registration.
- Self-tests are default-off; normal build coverage will not compile `tsnep_selftests.o` unless explicit test configurations enable it.
- The vendor gate defaults to enabled, but disabling it hides the driver entirely even on systems with matching hardware.

## Test/Build Signals
- Configuration signals are `CONFIG_NET_VENDOR_ENGLEDER=y`, `CONFIG_TSNEP=m` or `=y`, and optional `CONFIG_TSNEP_SELFTESTS=y`.
- Build signals are successful creation of the `tsnep` module or built-in object and correct inclusion or exclusion of `tsnep_selftests.o` based on the self-test symbol.
