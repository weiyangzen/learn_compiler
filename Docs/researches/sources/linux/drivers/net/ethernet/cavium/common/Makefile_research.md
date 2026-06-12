# Research: sources/linux/drivers/net/ethernet/cavium/common/Makefile

## Purpose
This Makefile builds the common Cavium PTP clock object when `CONFIG_CAVIUM_PTP` is selected.

## Important APIs/Data Structures
- `obj-$(CONFIG_CAVIUM_PTP) += cavium_ptp.o` is the only build rule.

## Control Flow
There is no runtime control flow. This file only maps the Kconfig symbol to the common PTP driver object.

## Dependencies
- It depends directly on the Kconfig symbol `CONFIG_CAVIUM_PTP`.
- The source object itself depends on PCI and the kernel PTP clock framework through the Kconfig constraints.

## Integration Points
- The parent Cavium Makefile descends into `common/` when the vendor subtree is enabled.
- Other Cavium drivers can include `cavium_ptp.h`; the object providing exported functions is present only when this rule is active.

## Risks
- Consumers must use the stubs in `cavium_ptp.h` or proper Kconfig dependencies because this Makefile will not build `cavium_ptp.o` unless `CONFIG_CAVIUM_PTP` is reachable.

## Test/Build Signals
- `CONFIG_CAVIUM_PTP=m` should produce a `cavium_ptp` module object.
- `CONFIG_CAVIUM_PTP=n` should still allow users of the header stubs to compile.
