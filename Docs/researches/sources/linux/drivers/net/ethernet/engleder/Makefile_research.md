# Research: sources/linux/drivers/net/ethernet/engleder/Makefile

## Purpose
- This Makefile describes how the Engleder TSN endpoint Ethernet driver is built from its source objects.
- It maps Kconfig symbols to the `tsnep` module or built-in object composition.

## Important APIs/Data Structures
- `obj-$(CONFIG_TSNEP) += tsnep.o` makes `tsnep.o` the composite target controlled by `CONFIG_TSNEP`.
- `tsnep-objs` lists the always-built implementation objects: main driver, ethtool, PTP, traffic control, RX flow classification, and XDP support.
- `tsnep-$(CONFIG_TSNEP_SELFTESTS)` conditionally adds `tsnep_selftests.o`.

## Control Flow
- Kbuild enters this directory from the parent Ethernet Makefile.
- If `CONFIG_TSNEP` is unset, no TSNEP objects are built.
- If `CONFIG_TSNEP` is `m` or `y`, Kbuild links the listed `tsnep-objs` into `tsnep.o`.
- If self-tests are enabled, the self-test object is linked into the same composite target.

## Dependencies
- Depends on Kconfig-provided `CONFIG_TSNEP` and `CONFIG_TSNEP_SELFTESTS`.
- Assumes the listed sibling source files provide all required internal symbols for the composite driver.
- The object list reflects feature dependencies declared in Kconfig, including PHYLIB, PAGE_POOL, PTP, TC, RXNFC, and XDP-related code paths.

## Integration Points
- Connects `Kconfig` selection to the actual TSNEP build product named `tsnep`.
- Ensures `tsnep_ethtool.c` is always linked when the driver is enabled, making `tsnep_ethtool_ops` available to the main driver.
- Conditionally links self-test support used by the inline declarations in `tsnep.h`.

## Risks
- A missing object in `tsnep-objs` will produce unresolved internal symbols at link time, especially because `tsnep.h` declares cross-module helpers.
- Self-test code may receive less compile coverage because it is not part of the default object list.
- Feature objects are all linked unconditionally except self-tests, so build dependencies must remain aligned with Kconfig.

## Test/Build Signals
- Build signal with `CONFIG_TSNEP=m` is a linked `tsnep.ko` containing `tsnep_main.o`, `tsnep_ethtool.o`, `tsnep_ptp.o`, `tsnep_tc.o`, `tsnep_rxnfc.o`, and `tsnep_xdp.o`.
- Build signal with `CONFIG_TSNEP_SELFTESTS=y` is inclusion of `tsnep_selftests.o` without unresolved self-test symbols.
