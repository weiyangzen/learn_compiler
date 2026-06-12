# Research: sources/linux/drivers/net/ethernet/intel/iavf/Makefile

## Purpose
This Makefile defines how the Intel Ethernet Adaptive Virtual Function (`iavf`) driver is built in the kernel tree. It lists the object composition for the driver and conditionally adds PTP support.

## Important APIs/Data Structures
- `ccflags-y` and `subdir-ccflags-y` add the driver source directory to include search paths.
- `obj-$(CONFIG_IAVF) += iavf.o` wires the driver object to the `CONFIG_IAVF` Kconfig option.
- `iavf-y` aggregates the core objects: main driver, ethtool, virtchnl, Flow Director, advanced RSS, TX/RX, common helpers, and AdminQ.
- `iavf-$(CONFIG_PTP_1588_CLOCK) += iavf_ptp.o` adds PTP support when the kernel PTP clock option is enabled.

## Control Flow
- Kbuild evaluates configuration symbols and builds `iavf.o` from the listed component objects when `CONFIG_IAVF` is enabled.
- PTP object inclusion is conditional and therefore changes available runtime capabilities without changing the base object list.

## Dependencies
- Depends on kernel Kbuild conventions and Kconfig symbols `CONFIG_IAVF` and `CONFIG_PTP_1588_CLOCK`.
- The object list depends on source files in the same directory, including several files outside this work item.

## Integration Points
- Integrates the iavf driver into the kernel drivers/net/ethernet/intel build.
- Ensures `iavf_adv_rss.o`, `iavf_common.o`, and `iavf_adminq.o` from this work item are linked into the final driver object.

## Risks
- Omitting an object from `iavf-y` can produce unresolved symbols or silently drop functionality.
- Conditional PTP linkage must stay aligned with header fields and call sites guarded by PTP configuration.
- Include path changes can expose unintended local header shadowing if file names conflict.

## Test/Build Signals
- `CONFIG_IAVF=m` should produce `iavf.ko`; `CONFIG_IAVF=y` should link the driver into the kernel image.
- Builds with and without `CONFIG_PTP_1588_CLOCK` verify the optional object boundary.
