# Research: sources/linux/drivers/net/ethernet/chelsio/Kconfig

## Purpose
This Kconfig file defines the Chelsio Ethernet driver configuration menu. It gates the vendor submenu behind PCI support and exposes symbols for the T1 `cxgb`, T3 `cxgb3`, T4/T5/T6 `cxgb4`, T4/T5/T6 VF `cxgb4vf`, optional T4 DCB and FCoE support, a shared Chelsio library, and the inline crypto submenu.

## Important APIs/Data Structures
- `config NET_VENDOR_CHELSIO` controls whether Chelsio device options are shown.
- `config CHELSIO_T1` builds the original Chelsio gigabit/10Gb driver and selects `CRC32` and `MDIO`.
- `config CHELSIO_T1_1G` enables extra gigabit PHY/switch support inside the T1 driver.
- `config CHELSIO_T3` builds the T3 driver and depends on `PCI && INET`, selecting firmware loading and MDIO.
- `config CHELSIO_T4` builds T4/T5/T6 support, depends on PCI, optional TLS compatibility, and optional PTP clock support, and selects firmware loading, MDIO, and zlib deflate.
- `config CHELSIO_T4_DCB` and `config CHELSIO_T4_FCOE` enable optional DCB and FCoE features for the T4-family driver.
- `config CHELSIO_T4VF` builds the SR-IOV VF driver.
- `config CHELSIO_LIB` is a hidden tristate common library symbol.

## Control Flow
There is no runtime control flow. The file controls which Chelsio driver directories and feature-specific objects can be selected by Kconfig and then compiled by the Chelsio Makefiles. If `NET_VENDOR_CHELSIO` is disabled, all nested driver prompts are skipped.

## Dependencies
- All visible Chelsio drivers require PCI either directly or through the vendor menu.
- T3 additionally depends on `INET`.
- T4 depends on a compatible TLS configuration and `PTP_1588_CLOCK_OPTIONAL`.
- DCB support depends on `CHELSIO_T4 && DCB`.
- FCoE support depends on `CHELSIO_T4 && CHELSIO_T4_DCB && FCOE`.
- The inline crypto submenu is included from `drivers/net/ethernet/chelsio/inline_crypto/Kconfig`.

## Integration Points
- `sources/linux/drivers/net/ethernet/chelsio/Makefile` consumes the main symbols to recurse into `cxgb`, `cxgb3`, `cxgb4`, `cxgb4vf`, `libcxgb`, and `inline_crypto`.
- `sources/linux/drivers/net/ethernet/chelsio/cxgb/Makefile` consumes `CHELSIO_T1` and `CHELSIO_T1_1G`.
- Driver source files use these symbols for conditional compilation and module selection.

## Risks
- `NET_VENDOR_CHELSIO=n` hides all subordinate prompts but does not itself build code, which can confuse configuration review.
- Optional T4 FCoE is chained through DCB; selecting FCoE requires the DCB option as well as the FCoE core.
- `CHELSIO_LIB` has no prompt and must be selected by other features, so missing selects can cause unresolved shared-library dependencies.
- T4's TLS dependency is expressed as `(TLS || TLS=n)`, which prevents incompatible modular combinations and should be preserved carefully.

## Test/Build Signals
- Kconfig tests should cover vendor menu disabled, T1 built-in/module with and without `CHELSIO_T1_1G`, T3, T4 with optional DCB/FCoE, T4VF, and inline crypto configurations.
- Build signals include expected module names `cxgb`, `cxgb3`, `cxgb4`, and `cxgb4vf`, plus correct recursion into only the selected subdirectories.
