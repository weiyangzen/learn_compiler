# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/Makefile

## Purpose

This Makefile defines how the Linux kernel builds the `atl1e` Ethernet driver object. When `CONFIG_ATL1E` is enabled, Kbuild emits `atl1e.o` from `atl1e_main.o`, `atl1e_hw.o`, `atl1e_ethtool.o`, and `atl1e_param.o`.

Within this work item, only `atl1e_hw.o` and `atl1e_ethtool.o` plus the header were listed for research; the Makefile shows that the full driver also depends on main and parameter compilation units outside this restricted subset.

## Important APIs/Data Structures

There are no C APIs or data structures here. The important Kbuild declarations are:

- `obj-$(CONFIG_ATL1E) += atl1e.o`: include the driver when the kernel config symbol is selected.
- `atl1e-objs += atl1e_main.o atl1e_hw.o atl1e_ethtool.o atl1e_param.o`: aggregate these objects into one driver object.

This object list defines link-time symbol expectations. Symbols declared in `atl1e.h` but implemented outside the researched files, such as `atl1e_up()`, `atl1e_down()`, `atl1e_reinit_locked()`, and `atl1e_check_options()`, are expected to come from the other listed objects.

## Control Flow

There is no runtime control flow. Build control is conditional on `CONFIG_ATL1E`. If selected, the four object files are compiled and linked into a single driver.

The build composition implies runtime layering: `atl1e_main.o` likely owns PCI/netdev lifecycle and packet path; `atl1e_hw.o` owns register-level hardware helpers; `atl1e_ethtool.o` owns ethtool callbacks; `atl1e_param.o` owns module/options handling.

## Dependencies

The Makefile depends on Linux Kbuild semantics and the `CONFIG_ATL1E` Kconfig symbol. It also depends on all four named source files existing and compiling under the same configuration.

Because this work item does not include `atl1e_main.c`, `atl1e_param.c`, or `atl1e_hw.h`, any report about their internal behavior would be out of scope. Their presence is only a build/integration fact established by this Makefile and declarations in `atl1e.h`.

## Integration Points

The Makefile integrates `atl1e` into the kernel build as a single driver object. It also integrates the researched files with unresearched but build-linked files. For example, `atl1e_ethtool.c` calls `atl1e_down()`, `atl1e_up()`, `atl1e_reinit_locked()`, and `atl1e_reset_hw()`, while this Makefile ensures those references can be resolved in the aggregate object.

## Risks

The primary risk is incomplete or incorrect object aggregation. Omitting `atl1e_param.o` could remove option handling; omitting `atl1e_main.o` would leave lifecycle symbols unresolved; omitting `atl1e_hw.o` or `atl1e_ethtool.o` would remove core hardware or ethtool support.

Since all objects link into one driver, changes to helper prototypes in headers must be coordinated across both researched and unresearched compilation units.

## Test/Build Signals

The direct signal is a successful kernel build with `CONFIG_ATL1E=y` or `CONFIG_ATL1E=m`. Link errors would expose missing cross-object symbols. Runtime smoke tests would confirm that the `atl1e` driver registers, probes supported hardware, and exposes ethtool functionality from the linked ethtool object.
