# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/Makefile

## Purpose
This Makefile defines how the Marvell PPv2 driver is built by Kbuild. It creates the `mvpp2.o` composite object when `CONFIG_MVPP2` is enabled and selects the core translation units that make up the driver.

## Important APIs and Data Structures
- `obj-$(CONFIG_MVPP2) := mvpp2.o` ties the driver object to the kernel configuration symbol.
- `mvpp2-y := mvpp2_main.o mvpp2_prs.o mvpp2_cls.o mvpp2_debugfs.o` declares the mandatory objects linked into `mvpp2.o`.
- `mvpp2-$(CONFIG_MVPP2_PTP) += mvpp2_tai.o` conditionally adds timestamping/TAI support.

## Control Flow
There is no runtime control flow. Build flow is controlled by Kbuild variable expansion: enabling `CONFIG_MVPP2` builds the composite object, and enabling `CONFIG_MVPP2_PTP` adds the PTP component to that composite.

## Dependencies
The file depends on Linux Kbuild conventions for composite objects. Within this subset, it explicitly includes `mvpp2_cls.o` and `mvpp2_debugfs.o`, while `mvpp2.h` provides shared declarations used by those C files.

## Integration Points
- The Makefile is the build-time integration point between kernel configuration and the PPv2 driver sources.
- `mvpp2_cls.c` and `mvpp2_debugfs.c` are mandatory parts of `mvpp2.o`, so classifier and debugfs helpers are expected to compile with the core driver whenever `CONFIG_MVPP2` is enabled.
- `mvpp2_tai.o` is optional and corresponds to the conditional PTP prototypes/stubs visible in `mvpp2.h`.

## Risks
- Because `mvpp2_debugfs.o` is always included with `CONFIG_MVPP2`, its debugfs API use must be valid under the driver's expected kernel configuration.
- Any missing symbol between the mandatory objects fails the whole `mvpp2.o` link.
- Conditional PTP code must remain consistent with `mvpp2.h` stubs so builds succeed with and without `CONFIG_MVPP2_PTP`.

## Test and Build Signals
- The primary signal is a successful kernel build with `CONFIG_MVPP2=y` or `m`.
- A second build should toggle `CONFIG_MVPP2_PTP` to validate both object lists.
- Link errors involving classifier, parser, debugfs, or TAI symbols would point to integration drift between this Makefile and the shared header declarations.
