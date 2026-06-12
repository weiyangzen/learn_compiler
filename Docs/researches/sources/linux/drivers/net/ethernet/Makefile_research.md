# Research: sources/linux/drivers/net/ethernet/Makefile

## Purpose
This Makefile maps Ethernet driver Kconfig symbols to object files and vendor subdirectories. It is the build aggregator for `drivers/net/ethernet`.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += directory/` descends into vendor driver directories.
- `obj-$(CONFIG_...) += file.o` builds standalone Ethernet objects in this directory.
- Relevant work-item entries include `CONFIG_NET_VENDOR_ACTIONS`, `CONFIG_NET_VENDOR_ADAPTEC`, `CONFIG_GRETH`, `CONFIG_NET_VENDOR_ADI`, and `CONFIG_NET_VENDOR_AGERE`.
- Standalone entries include `ec_bhf.o`, `jme.o`, `korina.o`, `lantiq_etop.o`, `lantiq_xrx200.o`, `fealnx.o`, `ethoc.o`, and `oa_tc6.o`.

## Control Flow
Kbuild evaluates each `obj-*` line after Kconfig resolution. Enabled or modular symbols append the associated object or directory to the build. Vendor subdirectory Makefiles then perform the final driver object selection.

## Dependencies
The file depends on Kbuild conventions and Kconfig symbols defined in `drivers/net/ethernet/Kconfig` and vendor Kconfig files. Its correctness depends on matching directory names and object names in the source tree.

## Integration Points
It integrates Kconfig selections with compilation. For this work item, `CONFIG_NET_VENDOR_ACTIONS` reaches `actions/Makefile`, `CONFIG_NET_VENDOR_ADAPTEC` reaches `adaptec/Makefile`, `CONFIG_NET_VENDOR_ADI` reaches `adi/Makefile`, `CONFIG_NET_VENDOR_AGERE` reaches `agere/Makefile`, and `CONFIG_GRETH` directly reaches `aeroflex/Makefile`.

## Risks
Symbol mismatches silently omit drivers from builds or include directories under the wrong conditions. The Aeroflex subtree is gated directly by `CONFIG_GRETH`, unlike most vendor directories that have vendor gate symbols, so changes to GRETH Kconfig must preserve that relationship. Directory ordering can matter where shared objects or generated headers have implicit assumptions.

## Test/Build Signals
Build signals include `make drivers/net/ethernet/` selecting only the expected objects for a given `.config`, and no "No rule to make target" errors for referenced object files or subdirectories. Comparing generated build commands against enabled config symbols validates the Kconfig-to-Makefile linkage.
